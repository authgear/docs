---
description: Authentication for PHP websites with Authgear and OAuth2
---

# PHP

Using OAuth, you can use Authgear to add user authentication in a vanilla PHP application.

In this guide, we'll cover how to implement OAuth 2.0 login in a regular PHP web application with Authgear as the Identity Provider.

### What You Will Learn

At the end of this post, you'll learn the following:

* How to create an Authgear Application
* How to sign in with Authgear from a PHP app
* How to request user info from Authgear
* How to use a refresh token
* And finally how to log users out, revoke the refresh token and end the Authgear session.

### Prerequisites

To follow along, you'll need the following:

* PHP 8.2 or later (E.g XAMPP for testing offline on Windows devices)
* An Authgear account. [Sign up](https://accounts.portal.authgear.com/signup) for free if you don't have an account yet.
* [Composer](https://getcomposer.org/download/) (PHP package manager) installation
* Your preferred code editor (e.g VS Code).

#### What We Will Build

In this guide, we'll build a basic PHP application that lets a user sign in with Authgear, using any of the sign-in methods enabled in your Authgear project.

The application will welcome the user with their email address after they sign in successfully. If the user is not signed in, the application will display links to Register or Login.

The following screenshot shows what the User Interface for the app will look like:

<figure><img src="../../.gitbook/assets/php-demo-landing-page.png" alt=""><figcaption></figcaption></figure>

### How to Add User Authentication to PHP with Authgear

Now let's dive into the actual steps of how to add Authgear to a PHP application.

### Part 1: Configure an Authgear Application

Under this section, we will cover the steps for configuring the Authgear application our PHP website will be connecting to. We'll do all these configurations in the Authgear Portal.

#### Step 1: Set up Authgear Application

The first step is to create a new application in the Authgear [Portal](https://portal.authgear.com).

Log in to the Authgear Portal and select your project (or create a new one if you don't have any yet). Go to **Applications** > **Client Applications** in the sidebar, then click **Add Application**.

<figure><img src="../../.gitbook/assets/portal-client-applications.jpg" alt="Client Applications page in the Authgear Portal"><figcaption><p>Client Applications</p></figcaption></figure>

On the **New Application** page, enter a **Name** (for example, "My App") and select the **Other OIDC/SAML compatible** card under **Other**. There is no card for plain PHP, and this card creates the same kind of server-side application (Confidential Client) as the framework cards. Then click **Create application**.

Open the **Settings** tab of the new application. The **Basic Info** section shows the `Client ID` and the **Client Secrets** section shows the `Client Secret` (click **Reveal** if it is hidden). We'll use both values later in this tutorial, so note them down.

The **Settings** tab also lists the endpoints and the Authorized Redirect URIs.

#### Step 2: Authorized Redirect URIs

The Authorized Redirect URIs section contains a link to the page you want Authgear to redirect users to after login.

On the **Settings** tab, go to the **URIs** section. Under **Authorized Redirect URIs**, replace the default `http://localhost/after-authentication` with a page on your application, then click **Save**. For our example PHP application the value will be `http://localhost` because we plan to test run it offline using XAMPP. Also, try to note this value down as we'll be using it in later steps.

Under **Post Logout Redirect URIs**, add the page Authgear should send users back to after they log out. For our example, add `http://localhost` here too.

<figure><img src="../../.gitbook/assets/portal-settings-uris-web.jpg" alt="URIs section of the application settings"><figcaption><p>Authorized Redirect URIs</p></figcaption></figure>

### Part 2: Implement PHP Project

Here we will cover the steps for implementing a PHP website that interacts with Authgear using the Open ID Connect (OIDC) standard.

#### Step 1: Create a PHP Project

Create a new PHP project on your computer and add an `index.php` file to the root of the project folder.

Add the following code to index.php to create the User Interface of the example app.

```php
<?php
$appUrl = "REPLACE WITH YOUR AUTHGEAR PROJECT URL";
?>
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>PHP Demo - Home</title>
</head>
<body style="background-color: #DEDEDE">
    <div style="max-width: 650px; margin: 16px auto; background-color: #FFFFFF; padding: 16px;">
        <h3>Hello world!</h3>
        <p>This demo app shows you how to add user authentication to your app using Authgear</p>
        <p>Checkout <a href="https://docs.authgear.com">docs.authgear.com</a> to learn more about adding Authgear to your apps.</p>
        
        <p><a href="login.php">Login</a></p>
        <p><a href="logout.php">Logout</a></p>
    </div>
</body>
</html>
```

**Note**: The Login and Logout links in the above code currently point to login.php and logout.php respectively, we'll create both files later.

#### Step 2: Add Authgear Configuration to PHP Project

In this step, we'll add our Authgear application configuration to the PHP project.

We'll use the [OAuth 2.0 Client](https://github.com/thephpleague/oauth2-client) PHP package for the configuration.

Install the package manually from Github or via Composer by running the following command from your PHP project's root directory:

```sh
composer require league/oauth2-client
```

Next, after the package is installed, create a new `config.php` file in the PHP project folder. Add the following code to the file:

```php
<?php
require 'vendor/autoload.php';

$appUrl = "PLACE_YOUR_PROJECT_URL_HERE";
$clientID = "PLACE_YOUR_CLIENT_ID_HERE";
$clientSecret = "PLACE_YOUR_CLIENT_SECRET_HERE";
$redirectUri = "PLACE_YOUR_REDIRECT_URI_HERE";
$postLogoutRedirectUri = "PLACE_YOUR_POST_LOGOUT_REDIRECT_URI_HERE";

$provider = new \League\OAuth2\Client\Provider\GenericProvider([
    'clientId'                => $clientID,    // The client ID assigned to you by the provider (authgear).
    'clientSecret'            => $clientSecret,    // The client secret is assigned to you by the provider.
    'redirectUri'             => $redirectUri, // The authorized Redirect URI you specified in your authgear app.
    'urlAuthorize'            => $appUrl.'/oauth2/authorize',
    'urlAccessToken'          => $appUrl.'/oauth2/token',
    'urlResourceOwnerDetails' => $appUrl.'/oauth2/userinfo',
    'scopes' => 'openid offline_access'
]);
?>
```

**Note**: Replace the values for `$appUrl`, `$clientID`, `$clientSecret`, `$redirectUri` and `$postLogoutRedirectUri` with the corresponding values from the Authgear application you created in Part 1.

Including the `offline_access` scope is required to get a refresh token from Authgear.

#### Step 3: Add Login Authorization

The flow for Login on our app is as follows:

1. The user clicks on the Login button
2. User is redirected to the Authgear authorization page where they can sign in using email and password or any other sign-in methods you have enabled for your Authgear project.
3. The user is redirected back to your website with an authorization code.

In order to implement the above, you need to create a `login.php` file in your project's root directory. Add the following code to the login.php file:

```php
<?php
include "config.php";
session_start();

if (!isset($_GET['code'])) {
    // Fetch the authorization URL from the provider; this returns the
    // urlAuthorize option and generates and applies any necessary parameters
    // (e.g. state).
    $authorizationUrl = $provider->getAuthorizationUrl();

    // Store the state so index.php can check it on the callback (login CSRF
    // protection).
    $_SESSION['oauth2state'] = $provider->getState();

    // Redirect the user to the authorization URL.
    header('Location: ' . $authorizationUrl);
    exit;
}
?>
```

At this point, if you try running the example app in a browser and click the Login link in index.php, your app should redirect to the Authgear login page. If you sign in successfully, you should be redirected back to the redirect URL you specified earlier in your project configuration.

<figure><img src="../../.gitbook/assets/authgear-authorization-page (1).png" alt=""><figcaption></figcaption></figure>

Authgear will redirect to your Authorized Redirect URI with extra parameters like `code` or an error message in the URL. The value for the code parameter is your authorization code. In the next step, we'll use the authorization code to generate an access token.

#### Step 4: Get Access Token and Request User Info

Usually, after successful sign-in, you'll want to start using the current user's info to offer custom experience in your app.

In this step, we'll use the PHP OAuth 2.0 Client once more to interact with our Authgear app.

First, open `index.php` and search for the line with the following code:

```php
$appUrl = "REPLACE WITH YOUR AUTHGEAR PROJECT URL";
```

Replace the above line with this code:

```php
include "config.php";
session_start();

// if code is set, get access token
if (isset($_GET['code'])) {
    // Reject a callback this browser did not start. The state is single use.
    $expectedState = $_SESSION['oauth2state'] ?? null;
    unset($_SESSION['oauth2state']);
    if (!is_string($_GET['state'] ?? null) || !is_string($expectedState) || !hash_equals($expectedState, $_GET['state'])) {
        http_response_code(400);
        exit('Invalid state');
    }

    $code = $_GET['code'];

    try {
        $accessToken = $provider->getAccessToken('authorization_code', [
            'code' => $code
        ]);
        $_SESSION['accessToken'] = $accessToken;
        $_SESSION['refreshToken'] = $accessToken->getRefreshToken(); //store refresh token so that you can use it later
        $_SESSION['idToken'] = $accessToken->getValues()['id_token'] ?? null; // id_token_hint for logout
    } catch (\League\OAuth2\Client\Provider\Exception\IdentityProviderException $e) {
        // Failed to get the access token or user details.
        exit($e->getMessage());
    }

    header("Location: /");
}
```

The above code first checks that the `state` in the URL matches the one `login.php` saved in the session, and rejects the request if it does not. Without this check, an attacker could send a victim a link with the attacker's own authorization code and sign the victim in to the attacker's account. It then exchanges the authorization code returned in the redirect for an access token. It then stores the access token in the PHP session so that we can use this token in future requests to protected resources, along with the refresh token and the ID token, which we'll use to log out. Finally, it redirects to the home page to remove the used code from the URL.

Now that we have the access token, let's try to get the current user's details. To do that, update the HTML part in index.php like this:

```php
<div style="max-width: 650px; margin: 16px auto; background-color: #FFFFFF; padding: 16px;">
        <h3>Hello world!</h3>
        <p>This demo app shows you how to add user authentication to your app using Authgear</p>
        <p>Checkout <a href="https://docs.authgear.com">docs.authgear.com</a> to learn more about adding Authgear to your apps.</p>
        <?php
        if (isset($_SESSION['accessToken'])) {

            //if access token exists in session, attempt to fetch user info
            $storedAccessToken = $_SESSION['accessToken'];
            $resourceOwner = $provider->getResourceOwner($storedAccessToken);
            $userInfo = $resourceOwner->toArray();

            echo "Welcome back " . ($userInfo['email'] ?? $userInfo['sub']); // not every user has an email
            echo "<br/>";
            echo '<a href="logout.php">Logout</a>';
            
        } else { ?>
        <p><a href="login.php">Login</a></p>
        
        <?php
        } 
        ?>
    </div>
```

Now test the app on your browser again and you should get the following page after login:

<figure><img src="../../.gitbook/assets/php-demo-loggin-in.png" alt=""><figcaption></figcaption></figure>

We've successfully added user authentication to our PHP app using Authgear as the identity provider. The above page displays a welcome message with the email address the user registered with. A user without an email address sees their user ID (`sub`) instead. You can display other info about the user from the value of `$userInfo` variable.

#### Step 5: Getting and Using a Refresh Token

In OAuth 2.0, a refresh token is a key that's usually included in the response from the token endpoint when a client application exchanges the authorization code for an access token.

Access tokens expire after some time. Hence, we can use this refresh token to request a new access token without requiring our application users to log in again. In this step, we'll show you how to use the refresh token.

In the last step, we stored the value for the refresh token in the `$_SESSION['refreshToken']` variable. So, to get the refresh token, simply read the value from that variable.

Now, add the following code to index.php to read and use the refresh token to get a new access token:

First, find the line with the following code:

```php
$resourceOwner = $provider->getResourceOwner($storedAccessToken);
```

Replace that line with the following blocks of code:

```php
if ($storedAccessToken->hasExpired()) {              
    $newAccesstoken = $provider->getAccessToken('refresh_token', [
        'refresh_token' => $_SESSION['refreshToken']
    ]);

    $_SESSION['accessToken'] = $newAccesstoken;
    $resourceOwner = $provider->getResourceOwner($newAccesstoken);
} else {
    $resourceOwner = $provider->getResourceOwner($storedAccessToken);
}
```

**Note:** It is required to include **offline\_access** in your OAuth 2.0 scopes to get a refresh token from Authgear.

#### Step 6: Logout

Logging out takes two steps. First, revoke the refresh token with Authgear's token revoke endpoint, so it can no longer be used. Then end the user's Authgear session with the end session endpoint. Otherwise the next login would sign the user straight back in without asking for credentials.

Create a new `logout.php` file in your project directory then add the following code to the file:

```php
<?php
include "config.php";
session_start();
$idToken = $_SESSION['idToken'] ?? null;
if (isset($_SESSION['refreshToken'])) {
    $options = [];
    $options['headers']['content-type'] = 'application/x-www-form-urlencoded';
    $options['body'] = http_build_query(['token'=>$_SESSION['refreshToken']]);
    $request = $provider->getRequest(
        'POST',
        $appUrl. '/oauth2/revoke',
        $options
    );
    $provider->getResponse($request);
}
$_SESSION = [];
session_destroy();

// End the Authgear session too, then return to the post logout redirect URI.
$params = ['post_logout_redirect_uri' => $postLogoutRedirectUri];
if ($idToken !== null) {
    $params['id_token_hint'] = $idToken;
}
header('Location: ' . $appUrl . '/oauth2/end_session?' . http_build_query($params));
exit;
```

The above code revokes the refresh token and destroys the PHP session. It then redirects to Authgear's end session endpoint. `id_token_hint` tells Authgear which session to end, so it logs the user out without asking. Authgear then redirects back to `post_logout_redirect_uri`, which must be one of the **Post Logout Redirect URIs** you added in Part 1.

### Summary

In this post, we covered how to get started with adding Authgear to a regular web app built with PHP and no framework.

We also tried out an example of using the Authgear authorization code to retrieve an access token, then we used the token to access the user info endpoint.

Here's a link complete source code for [our example app on Github](https://github.com/authgear/authgear-example-php).

There's so much more you can do with Authgear and you can continue learning by checking out more topics on the [documentation page](../../README.md).
