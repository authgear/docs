---
description: Authentication for Express.JS apps with Authgear and OAuth2
---

# Express

Authgear makes it easy to add user authentication to a regular web app that is not powered by any framework. You can do this by integrating Authgear into your application as an OIDC identity provider.

In this post, you'll learn how to add user authentication to an Express.js application using Authgear.

### What You Will Learn

* How to create an Authgear Application.
* How to add User Login to an Express app using Authgear.
* How to request user info from Authgear.

### Pre-requisites

You'll need the following to follow along with this tutorial:

* Node.js 20 or later
* A free Authgear account. Sign up for one [here](https://portal.authgear.com/).

Follow this guide to add user authentication to an Express application using Authgear in 🕐 **15-minute**.

{% hint style="info" %}
**Check out and clone** [**the Sample Project on GitHub**](https://github.com/authgear/authgear-example-express)**.**
{% endhint %}

## Setup Application in Authgear

Log in to the [Authgear Portal](https://portal.authgear.com/) and select your project to perform the steps in this section.

### Create an application in the Portal

In this step, you'll create the Authgear client application that the Express app uses to connect to Authgear.

In the Portal, go to **Applications** > **Client Applications** in the sidebar. Then click **Add Application**.

<figure><img src="../../.gitbook/assets/portal-client-applications.jpg" alt="Client Applications page in the Authgear Portal"><figcaption><p>Client Applications</p></figcaption></figure>

On the **New Application** page, enter a **Name** (for example, "My App") and select the **Express.js** card under **Website**. Under **How does your backend authenticate users with Authgear?**, keep **OIDC tokens (recommended)** selected. Then click **Create application**.

<figure><img src="../../.gitbook/assets/portal-new-app-express.jpg" alt="New Application page with the Express.js card selected"><figcaption><p>Select Express.js</p></figcaption></figure>

The application opens on the **Quick Start** tab. Open the **Settings** tab to find the values for your Express app:

* **Client ID** and **Endpoint** are in the **Basic Info** section.
* **Client Secret** is in the **Client Secrets** section. Click **Reveal** if it is hidden.

{% hint style="info" %}
Note the Client ID, Client Secret and Endpoint for your new application. You'll use them in a later step to configure your Express app.
{% endhint %}

### Configure Authorize Redirect URI

The Authorized Redirect URI should be a page on your Express application where you make an HTTP(S) request to the Authgear token endpoint and exchange an Authorization Code for an Access Token.

For the demo Express application in this guide, this URL is `http://localhost:3000/auth-redirect`. On the **Settings** tab, go to the **URIs** section. Under **Authorized Redirect URIs**, replace the default `http://localhost/after-authentication` with `http://localhost:3000/auth-redirect`.

The logout route in [Step 5](express.md#step-5-logout) redirects users back to `http://localhost:3000`. Click **More options**, then click **Add URI** under **Post Logout Redirect URIs** and enter `http://localhost:3000`.

<figure><img src="../../.gitbook/assets/portal-settings-uris-web.jpg" alt="URIs section of the application settings"><figcaption><p>Authorized Redirect URIs and Post Logout Redirect URIs</p></figcaption></figure>

Click **Save** to keep your changes.

## How to Add User Authentication to Express.js App using Authgear

In this section, we'll be building a simple Express app that has the following features:

* A landing page with a login link that takes users to the login route.
* A `/login` route that initiates the authentication flow.
* Logic that exchanges the authorization code from Authgear for an access token.
* A page that uses that access token to fetch user info from Authgear.
* A logout button to end the current user session.
* Refresh access token.

### Step 1: Create Express App

It is now time to create the Express app that will be connecting to our Authgear client application. Run the following commands to create a new folder for the project and set it as your current working directory:

```sh
# create project directory
mkdir my-express-app
#set project directory as current working directory
cd my-express-app
```

#### Install basic project dependencies

Next, install the Express npm package and other dependency packages like `axios`, `nodemon`, `session`, and `dotenv`.

We'll be using the `axios` library to make HTTP requests in the example app. We'll also use `nodemon` to add hot reload to our development environment. Run the following commands from the root of your Express project directory to install Express and other dependencies:

```sh
# Generate package.json
npm init -y
# Install Express 
npm install express
# Install axios
npm install axios
# Install express-session
npm install express-session
# Install dotenv
npm install dotenv
# Install Nodemon (Used to add hot reload to JavaScript development)
npm install -D nodemon
```

#### Create `app.js` file

Once Express and the other dependencies are installed, create a new `app.js` file in the root of your project folder and add the following code to the file:

```javascript
//app.js
const crypto = require("node:crypto");
const express = require('express');
const axios = require("axios");
const session = require("express-session");
require("dotenv").config({ quiet: true });

if (!process.env.SESSION_SECRET) {
  throw new Error("SESSION_SECRET is not set. Add a long random string to .env.");
}

const app = express();
const port = process.env.PORT || 3000;
app.use(express.urlencoded({ extended: true }));
app.use(
  session({
    secret: process.env.SESSION_SECRET,
    resave: false,
    saveUninitialized: false,
    cookie: {},
  })
);

app.get("/", async (req, res) => {
    res.send(`
        <div style="max-width: 650px; margin: 16px auto; background-color: #EDEDED; padding: 16px;">
          <p>Hi there!</p>
          <p>This demo app shows you how to add user authentication to your Express app using Authgear</p>
            <p>Checkout <a href="https://docs.authgear.com">docs.authgear.com</a> to learn more about adding Authgear to your apps.</p>
          <a href="/login">Login</a>
        </div>
      `);
  });

app.get("/login", async(req, res) => {
    // TODO add implementation here
});

app.get("/auth-redirect", async(req, res) => {
    // TODO add implementation here
});

app.listen(port, () => {
    console.log(`server started on port ${port}!`);
});
```

Create a `.env` file in the root directory of your project and set `SESSION_SECRET` to a long random string. express-session signs the session cookie with it, and the app refuses to start without it:

```
SESSION_SECRET=<SESSION_SECRET>
```

Generate a value with `openssl rand -base64 32`. Never commit `.env`.

#### **Update package.json**

Add the following code to the `scripts` section of the `package.json` file in the root directory of your Express project:

```json
"start": "node app.js",
"dev": "nodemon app.js"
```

#### Checkpoint

Now run the `npm run dev` command and you should get a page like this on a web browser when you visit `localhost:3000`:

<figure><img src="../../.gitbook/assets/authgear-example-express-land.png" alt=""><figcaption><p>express demo app homepage</p></figcaption></figure>

### Step 2: Implement Login Route

Here we'll be implementing the login route in our Express app. This route will initiate the authentication flow by redirecting the user's browser to the login page (AuthUI). This process involves redirecting the user to your Authgear project/client application's authorization URL (`https://<AUTHGEAR_ENDPOINT>/oauth2/authorize` ).

Update the code for the `app.get("/login", ...)` route to the following:

```javascript
app.get("/login", async(req, res) => {
    const scopes = "openid offline_access";
    const authorizedUrl = new URL("/oauth2/authorize", process.env.AUTHGEAR_ENDPOINT);
    authorizedUrl.searchParams.set('client_id', process.env.AUTHGEAR_CLIENT_ID);
    authorizedUrl.searchParams.set('redirect_uri', process.env.AUTHGEAR_REDIRECT_URL);
    authorizedUrl.searchParams.set('response_type', 'code');
    authorizedUrl.searchParams.set('scope', scopes);
    // Random state, checked in /auth-redirect, so a callback the user did not
    // start (login CSRF) is rejected.
    const state = crypto.randomBytes(16).toString("base64url");
    req.session.oauth_state = state;
    authorizedUrl.searchParams.set('state', state);
    res.redirect(authorizedUrl.toString());
});
```

The `state` parameter is a random value that Authgear sends back unchanged with the authorization code. Your app stores it in the session and checks it in the next step, so it only accepts a login that started in the same browser.

Add your Authgear client application configuration (Client ID, secret, endpoint) to the `.env` file using the following fields:

```
AUTHGEAR_CLIENT_ID=<CLIENT_ID>
AUTHGEAR_CLIENT_SECRET=<CLIENT_SECRET>
AUTHGEAR_ENDPOINT=<AUTHGEAR_ENDPOINT>
AUTHGEAR_REDIRECT_URL=http://localhost:3000/auth-redirect
```

Copy the Client ID, Client Secret and Endpoint from the **Settings** tab of the client application you created in [Create an application in the Portal](express.md#create-an-application-in-the-portal). On Authgear Cloud, the Endpoint looks like `https://<project_id>.authgear.cloud`.

Now if you save your code and restart your app, clicking on the Login link should redirect to the Authgear authorization page.

<figure><img src="../../.gitbook/assets/authgear-authui-login.png" alt=""><figcaption><p>authui login page</p></figcaption></figure>

On successful login, an authorization code will be sent back to your Express application.

### Step 3: Exchange Authorization Code For Access Token

After the user logs in and grants authorization to your app on the Login page, they are redirected back to the [redirect URL you specified earlier](express.md#configure-authorize-redirect-uri). In addition to this redirect, an authorization code is sent via a `code` URL query parameter.

In this step, we will be exchanging the authorization code for an access code that users can later use to access protected resources.

Update the code for the `app.get("/auth-redirect", ...)` route to the following:

```javascript
app.get("/auth-redirect", async(req, res) => {
        const expectedState = req.session.oauth_state;
        // Single use: a replayed callback finds no state.
        delete req.session.oauth_state;
        if (typeof req.query.state !== "string" || expectedState == null || req.query.state !== expectedState) {
          return res.status(400).send("Invalid state parameter");
        }

        if (req.query.code != null) {
            const data = {
              client_id: process.env.AUTHGEAR_CLIENT_ID,
              client_secret: process.env.AUTHGEAR_CLIENT_SECRET,
              code: req.query.code,
              grant_type: 'authorization_code',
              response_type: 'code',
              redirect_uri: process.env.AUTHGEAR_REDIRECT_URL
            };
        
            try {
              const tokenUrl = new URL("/oauth2/token", process.env.AUTHGEAR_ENDPOINT);
              const getToken = await axios.post(tokenUrl, data, {
                headers: { "Content-Type": "application/x-www-form-urlencoded" }
              });
        
              const accessToken = getToken.data.access_token;
        
              req.session.access_token = accessToken;
              req.session.id_token = getToken.data.id_token;
              res.redirect("/");

            } catch (error) {
              res.send("An error occurred! Login could not complete. Error data: " + error);
            }
          } else {
            res.send("No Authorization code in URL");
          }
        
});
```

The above code first checks that the `state` in the URL matches the one saved in the session by `/login`, and rejects the request if it does not. Without this check, an attacker could send a victim a link with the attacker's own authorization code and sign the victim in to the attacker's account.

It then sends an HTTP POST request to the token endpoint (`https://<AUTHGEAR_ENDPOINT>/oauth2/token`). The authorization code we got from the previous step is sent along with other client credentials in the HTTP request body. The header should contain `"Content-Type": "application/x-www-form-urlencoded"`

A valid access token is returned in the response to the HTTP(S) request in `response.data.access_token`. In the above code sample, we've saved this access token temporally using express-session so we can access it from `"/"` route after redirecting the user.

We can now use this access token to make authenticated requests to protected resources in our app or from the Authgear User Info endpoint. In the next step, we'll attempt to get the current user's info from Authgear using the access token.

### Step 4: Get User Info

Authgear provides an endpoint where your application can request user info (`https://<AUTHGEAR_ENDPOINT>/oauth2/userinfo`). This endpoint will return the user's details on Authgear like their email address, gender, full name, and more.

To get user info in our example app, update the `app.get("/", ...)` `app.js`, to use the following conditional statement to render a different block of code when a valid access token is set for the current session:

```javascript
app.get("/", async (req, res) => {
  if (req.session.access_token != null) {
    const accessToken = req.session.access_token;
    //Now use access token to get user info.
  try {
        const userInfoUrl = new URL(
            "/oauth2/userinfo",
            process.env.AUTHGEAR_ENDPOINT
          );
          const getUserInfo = await axios.get(userInfoUrl, {
            headers: { Authorization: "Bearer " + accessToken },
          });
          const userInfo = getUserInfo.data;
          res.send(`
              <div style="max-width: 650px; margin: 16px auto; background-color: #EDEDED; padding: 16px;">
                <p>Welcome ${userInfo.email}</p>
                <p>User Info:</p>
                <div>
                  <pre>${JSON.stringify(userInfo, null, 2)}</pre>
                </div>
                  <p> 
                      <a href="/logout">Logout</a>
                  </p>
              </div>
          `);
    }
    catch (error) {
        res.send("Unable to get User Info: " + error);
    }
  } else {
    res.send(`
            <div style="max-width: 650px; margin: 16px auto; background-color: #EDEDED; padding: 16px;">
              <p>Hi there!</p>
              <p>This demo app shows you how to add user authentication to your Express app using Authgear</p>
                <p>Checkout <a href="https://docs.authgear.com">docs.authgear.com</a> to learn more about adding Authgear to your apps.</p>
              <a href="/login">Login</a>
            </div>
          `);
  }
});
```

Here our app sends another HTTP(S) request, but this time to the user info endpoint and the request type is GET. The access token is sent as a _Bearer_ authorization header.

At this point, save all changes and restart the application. Try logging in all over again, at the end you should be greeted with "Welcome \[your email address]" and a dump of the response from the UserInfo endpoint if the access token in your authorization header is valid.

<figure><img src="../../.gitbook/assets/express-demo.png" alt=""><figcaption><p>express demo</p></figcaption></figure>

### Step 5: Logout

To allow your users log out, add a new `/logout` route to your Express application. Within the route, you'll implement code that will call express-session `destroy()` method to delete the access token from the session. Then you'll redirect the user to Authgear's logout endpoint to log the user's session on Authgear.

To redirect the user back to your Express app after they log out, `http://localhost:3000` must be in the **Post Logout Redirect URIs** of your client application. You added it in [Configure Authorize Redirect URI](express.md#configure-authorize-redirect-uri).

Your implementation of the logout route should look like this:

```javascript
app.get("/logout", async (req, res) => {
  const idToken = req.session.id_token;
  const endSessionUrl = new URL(
    "/oauth2/end_session",
    process.env.AUTHGEAR_ENDPOINT
  );
  // id_token_hint lets Authgear honor the post_logout_redirect_uri
  if (idToken != null) {
    endSessionUrl.searchParams.set("id_token_hint", idToken);
  }
  endSessionUrl.searchParams.set("post_logout_redirect_uri", "http://localhost:3000");

  // Remove access token, refresh token, and ID token from express-session
  req.session.destroy();

  res.redirect(endSessionUrl.toString());
});
```

Finally, place a link to the logout route below the `</pre>` tag using the following code:

```html
<a href="/logout">Logout</a>
```

### Step 6: Refresh Access Token

An access token is usually only valid for a short period. However, you can use the refresh token, also included in the response from the token endpoint in [step 3](express.md#step-3-exchange-authorization-code-for-access-token) to request a new access token.

{% hint style="info" %}
Note that you must include `offline_access` in the scope parameter of your authorization request to get a refresh token from Authgear.
{% endhint %}

We recommend that you check that an access token is still valid before using it in your authorization header to access protected resources like the User Info endpoint.

To add the capability of refreshing an expired access token to our Express app, add the following function to app.js:

```javascript
const refreshAccessTokenIfExpired = async (refreshToken, expiresAt, req) => {
    const currentTime = (new Date(Date.now()).getTime());
    if (expiresAt<currentTime) {
        const tokenUrl = new URL("/oauth2/token", process.env.AUTHGEAR_ENDPOINT);
        const data = {
            client_id: process.env.AUTHGEAR_CLIENT_ID,
            client_secret: process.env.AUTHGEAR_CLIENT_SECRET,
            grant_type: "refresh_token",
            refresh_token: refreshToken
          };

          try {
            const getToken = await axios.post(tokenUrl, data, {
              headers: { "Content-Type": "application/x-www-form-urlencoded" },
            });
        
            const accessToken = getToken.data.access_token;
            const expiresAt = new Date(Date.now()).getTime() + getToken.data.expires_in * 1000;
        
            req.session.access_token = accessToken;
            req.session.expire_at = expiresAt;
            return accessToken;
          } catch (error) {
            throw new Error('Failed to refresh access token: ' + error);
          }
    } else {
        return req.session.access_token;
    }
};
```

Next, find the following line within the `app.get("/auth-redirect", ...)` route:

```javascript
req.session.access_token = accessToken;
```

Add the following code just after the above line:

```javascript
req.session.expire_at = new Date(Date.now()).getTime() + getToken.data.expires_in * 1000;
req.session.refresh_token = getToken.data.refresh_token;
```

The above code will store the values of `refresh_token` and `expires_in` that were returned in [step 3](express.md#step-3-exchange-authorization-code-for-access-token) in express-session. To convert expire\_in to a time in the future, we multiply it by 1000 and add that to the current time.

Finally, find the following line in the `app.get("/", ...)` route:

```javascript
const accessToken = req.session.access_token;
```

Replace the above line with the following code:

```javascript
const accessToken = await refreshAccessTokenIfExpired(req.session.refresh_token, req.session.expire_at, req);
```

Now our Express app gets an access token by first calling the new `refreshAccessTokenIfExpired()` method. If the current access token is expired, the method will make a request to Authgear's token endpoint for a new access token. This request needs to have a `grant_type` of `refresh_token`, and the `refresh_token` should be included in the POST request body.

See more about refreshing access tokens [here](../../reference/tokens/refresh-token.md).

## Next steps, Calling an API <a href="#next-steps-calling-an-api" id="next-steps-calling-an-api"></a>

To access restricted resources on your backend application server, the HTTP requests should include the access token in their Authorization headers.

For example:

```javascript
axios.get("https://<your_backend_url>", {
        headers: { Authorization: "Bearer " + accessToken },
      });
```

### Conclusion

And there you have it, you've successfully added user authentication to your Express app using Authgear as the OAuth provider.

You can add so much more to your app with the new Authgear authentication, like protecting your own app endpoint with the access code. You can also store the access token securely to persist the user session using express-session and cookies.

Here's a link to the complete code for [our example code on Github](https://github.com/authgear/authgear-example-express).
