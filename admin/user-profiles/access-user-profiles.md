---
description: Learn how to access User Profiles
---

# Access User Profiles

Every user in your Authgear project has a [user profile](user-profile.md). It holds information such as their name and contact details, as [standard attributes](user-profile.md#standard-attributes) and the [custom attributes](user-profile.md#custom-attributes) you define. You can read and manage user profiles in these ways:

* [From the Authgear UI portal](access-user-profiles.md#id-1.-access-user-profiles-from-the-authgear-ui-portal).
* [From your apps using Authgear SDKs](access-user-profiles.md#id-2.-access-user-profiles-from-apps-using-authgear-sdks).
* [From the Admin API](access-user-profiles.md#id-3.-access-user-profiles-from-admin-api).
* [From the OIDC UserInfo endpoint](access-user-profiles.md#id-4.-access-user-profiles-from-the-oidc-userinfo-endpoint).
* [Embedded in the JWT access token](access-user-profiles.md#id-5.-embed-user-profiles-into-the-jwt-access-token).

{% hint style="info" %}
Standard attributes follow the OIDC standard for an end-user's identity information, so you can't add or delete them. To store other information, use custom attributes.
{% endhint %}

## Profile Attribute Access Rights

Every profile attribute has an access level for each of three roles. You set them from **User Profile** in the Authgear Portal, on the **Standard Attributes** or **Custom Attributes** tab.

| Role in the Portal | Who it controls                          | Where it applies                                                                                                                                        |
| ------------------ | ---------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Portal**         | Admins using the Authgear Portal         | **User Management** > a user > **Profile** tab                                                                                                          |
| **App**            | Your apps, using the user's access token | The [UserInfo endpoint](access-user-profiles.md#id-4.-access-user-profiles-from-the-oidc-userinfo-endpoint), including the SDK fetch user info function |
| **User Settings**  | The end-user                             | The [User Settings page](../../customization/ui-customization/built-in-ui/user-settings.md)                                                             |

The App role applies to first-party apps. A third-party app gets only the standard attributes its scopes allow.

Each role has one of three levels:

| Level         | Portal and User Settings          | App                                                |
| ------------- | --------------------------------- | -------------------------------------------------- |
| **Editable**  | Can view and change the attribute | Not available. The UserInfo endpoint is read-only. |
| **Read-only** | Can view but not change           | Attribute is included in the UserInfo response     |
| **Hidden**    | Attribute is not shown            | Attribute is omitted from the UserInfo response    |

{% hint style="info" %}
Access rights do not apply to the [Admin API](access-user-profiles.md#id-3.-access-user-profiles-from-admin-api), which always has full access to every attribute, or to the user object passed to the [JWT customization hook](add-custom-fields-to-a-jwt-access-token.md).
{% endhint %}

### Access groups

You set an attribute's access by choosing an access group. Each group sets the levels of all three roles:

| Access group         | Portal     | App        | User Settings | Use it for                                  |
| -------------------- | ---------- | ---------- | ------------- | ------------------------------------------- |
| **Full Access**      | Editable   | Read-only  | Editable      | Standard profile info, like a name          |
| **Admin Controlled** | Editable   | Read-only  | Read-only     | Info maintained by admins, like a job title |
| **Internal**         | Editable   | Hidden     | Hidden        | Internal data, like an ID from a CRM system |
| **Protected**        | Read-only  | Read-only  | Hidden        | Data set only through the Admin API         |
| **Custom**           | You choose | You choose | You choose    | Any other allowed combination               |
| **Hidden**           | Hidden     | Hidden     | Hidden        | Data not used in this project               |

Choose **Custom** to set each role's level yourself. Click **Save** to keep your changes.

<figure><img src="../../.gitbook/assets/user-profile-access-group-menu.png" alt="Access group menu with the levels each group sets for Portal, App and User Settings"><figcaption></figcaption></figure>

For example, with the default settings Email is in **Full Access**: an admin can change it in the Portal, your app can read it from the UserInfo endpoint, and the user can change it on the User Settings page. Name is in **Hidden**, so nobody sees it until you move it to another group.

Attributes in the Hidden group are not listed by default. To see them, select **Hidden** in the access group filter.

### Check what each role sees

The panel next to the attribute list shows the result of your settings. On a narrow screen, switch from **Edit** to **Result** to see it.

* **Role Preview** shows what one role sees: the user's Profile tab in the Portal, the UserInfo response, or the User Settings page.

<figure><img src="../../.gitbook/assets/user-profile-role-preview.png" alt="Role Preview showing the UserInfo response an app gets"><figcaption></figcaption></figure>

* **Access Overview** shows the level of every attribute for all three roles in one table.

<figure><img src="../../.gitbook/assets/user-profile-access-overview.png" alt="Access Overview listing each attribute's level for Portal, App and User Settings"><figcaption></figcaption></figure>

### Allowed combinations

The Portal enforces these rules:

* The Portal role always has at least as much access as the other two roles.
* If end-users can see an attribute, apps can see it too.
* App can only be Hidden or Read-only.
* Attributes used for login (email, phone number and username) can't be hidden from all three roles.

When you choose a level in **Custom** that would break a rule, the Portal adjusts the other roles to match.

### Defaults

Standard attributes are in **Full Access** or **Hidden** by default. See [Standard Attributes](user-profile.md#standard-attributes) for each one's default. New custom attributes start in **Internal**.

## How to Retrieve and Manage User Profiles

### Prerequisites

* **An Authgear account:** You need an Authgear account to follow this guide. If you don't have one, you can [create one for free](https://accounts.portal.authgear.com/signup).
* **A Registered App:** You need a [registered application](../../get-started/single-page-app/website.md#setup-application-in-authgear) (client) in Authgear.

### 1. Access user profiles from the Authgear UI portal

The Portal is the quickest way to view and manage user profiles.

<details>

<summary>Expand this to see the guide</summary>

To view a user's profile:

1. Go to the [Authgear Portal](https://portal.authgear.com/).
2. Go to **User Management** > **Users**.
3. Select the user.
4. Open the **Profile** tab on the **User Details** page.

<img src="../../.gitbook/assets/user-profile-user-details.png" alt="The Profile tab of a user's details page" data-size="original">

To manage access to standard attributes for all users:

Go to **Portal** > **User Profile** and open the **Standard Attributes** tab.

<img src="../../.gitbook/assets/user-profile-standard-attributes.png" alt="Standard Attributes tab of the User Profile page" data-size="original">

To manage access to custom attributes, or to add one:

Go to **Portal** > **User Profile**, open the **Custom Attributes** tab and click **Add New Attribute**.

<img src="../../.gitbook/assets/user-profile-custom-attributes.png" alt="Custom Attributes tab with Add New Attribute" data-size="original">

</details>

### 2. Access user profiles from apps using Authgear SDKs

After a user signs in, your app can read their profile. Most apps use the **fetch user info** function of an Authgear SDK to get the UserInfo object. To set up an SDK, follow the [getting started guide](../../get-started/start-building.md) for your platform. These snippets call fetch user info in each SDK:

{% tabs %}
{% tab title="JavaScript" %}
```javascript
try{
    const userInfo = await authgear.fetchUserInfo()
    // example: output the 'sub' attribute from userInfo to console
    // sub is a unique identifier for each user.
    // You can read other attributes such as email and phoneNumber depending on your login method
    console.log(userInfo.sub)
} catch(e) {
    // failed to fetch user info
}
```
{% endtab %}

{% tab title="iOS" %}
```swift
authgear.fetchUserInfo { userInfoResult in
    // sessionState is now up to date
    // it will change to .noSession if the session is invalid
    let sessionState = authgear.sessionState

    switch userInfoResult {
    case let .success(userInfo):
        // read the userInfo if needed
        let userId = userInfo.sub
        let email = userInfo.email
    case let .failure(error):
        // failed to fetch user info
        // the refresh token maybe expired or revoked
}
```
{% endtab %}

{% tab title="Android" %}
```kotlin
authgear.fetchUserInfo(new OnFetchUserInfoListener() {
    @Override
    public void onFetchedUserInfo(@NonNull UserInfo userInfo) {
        // sessionState is now up to date
        // read the userInfo if needed
        // example: output the 'sub' attribute from userInfo to LogCat
        // sub is a unique identifier for each user.
        // You can read other attributes such as email and phoneNumber depending on your login method
        Log.d("UserID:", userInfo.sub);
    }

    @Override
    public void onFetchingUserInfoFailed(@NonNull Throwable throwable) {
        // sessionState is now up to date
        // it will change to NO_SESSION if the session is invalid
    }
});
```
{% endtab %}

{% tab title="Flutter" %}
```dart
try {
  UserInfo userInfo = await authgear.getUserInfo();
  // read the userInfo if needed
  // example: output the 'sub' attribute from userInfo to console
  // sub is a unique identifier for each user.
  // You can read other attributes such as email and phoneNumber depending on your login method
  print(userInfo.sub);
} catch (e) {
  // failed to fetch user info
  // the refresh token maybe expired or revoked
}
// sessionState is now up to date
SessionState state = authgear.sessionState;
```
{% endtab %}

{% tab title="Xamarin" %}
```csharp
try
{
    var userInfo = await authgear.FetchUserInfoAsync()
    // example: output the 'sub' attribute from userInfo to console
    // sub is a unique identifier for each user.
    // You can read other attributes such as email and phoneNumber depending on your login method
    console.log(userInfo.sub)
}
catch
{
    // failed to fetch user info
    // the refresh token maybe expired or revoked
}
```
{% endtab %}
{% endtabs %}

{% hint style="info" %}
See the [UserInfo page](../../reference/apis/oauth-2.0-and-openid-connect-oidc/userinfo.md) for the shape of the UserInfo object and the profile attributes it can contain.
{% endhint %}

### 3. Access user profiles from Admin API

The [Admin API](../../reference/apis/admin-api/) is a GraphQL endpoint that your servers and services can use to read and change user profiles. You can try it in the [API Explorer](../../reference/apis/admin-api/#api-explorer), for example to search for a user and read or update their standard and custom attributes:

<details>

<summary>Expand this to see the guide</summary>

1. Go to the **Portal**.
2. Go to **Advanced** > **Admin API**.
3. Find the **GraphiQL Explorer** section.
4. Click **Open GraphiQL Explorer**.

<img src="../../.gitbook/assets/user-profile-admin-api.png" alt="The Admin API page with the GraphiQL Explorer section" data-size="original">

The explorer opens in a new browser tab.

<img src="../../.gitbook/assets/user-profile-graphiql.png" alt="A users query in GraphiQL returning standard and custom attributes" data-size="original">

5. Search for a user by email and select `standardAttributes` and `customAttributes`. For example:

```json5
query {
  users(
    searchKeyword: "jane.doe@example.com"
  ) {
    edges {
      node {
        standardAttributes
        customAttributes
      }
    }
  }
}
```

</details>

### 4. Access user profiles from the OIDC UserInfo endpoint

The OpenID Connect (OIDC) [UserInfo](../../reference/apis/oauth-2.0-and-openid-connect-oidc/userinfo.md) endpoint returns information about a user to a client that presents an access token issued by your project's **token endpoint**. The scopes of the access token decide which attributes the response includes, and the token must include the `openid` scope.

#### UserInfo Endpoint

The UserInfo endpoint returns claims about the signed-in end-user, including their standard and custom attributes.

The **fetch user info** function of the SDKs returns the same information as a `userInfo` object, which includes the user's unique identifier.

The `userInfo` object usually includes the attributes below. Others, such as email, phone number and custom attributes, are included when the user has them.

| Key         | Type      | Description                                                                                                                                                                                                           |
| ----------- | --------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| isAnonymous | _boolean_ | Whether the user is anonymous, that is, has no [identity](../../concepts/user-identity-and-authenticator.md#identity) or [authenticator](../../concepts/user-identity-and-authenticator.md#authenticator) is provided |
| isVerified  | _boolean_ | Whether the user completed the verification requirement                                                                                                                                                               |
| sub         | _string_  | Unique identifier of the user in your Authgear project                                                                                                                                                                |

To read a user's profile from the UserInfo endpoint:

<details>

<summary>Expand this to see the guide</summary>

Send a request to `/oauth2/userinfo` with the user's JWT access token in the header.

The examples below use **cURL**. You can also use [Postman](https://www.postman.com/) or a similar tool.

**Prerequisites**

* An application of type **OIDC Client Application** registered in the Authgear Portal.
* Your application set up to use Authgear as its OIDC provider. See the [getting started guide](../../get-started/start-building.md) for the steps.

**Step 1: Obtain an access token**

Your application needs a valid access token for the user to call the UserInfo endpoint.

To get one, exchange the **authorization code** you received after authorization for an access token at the **token endpoint**.

* The token endpoint is `https://<YOUR_AUTHGEAR_ENDPOINT>/oauth2/token`.
* Include parameters such as `grant_type=authorization_code`, `code=AUTHORIZATION_CODE`, `client_id=YOUR_CLIENT_ID`, `client_secret=YOUR_CLIENT_SECRET`, and `redirect_uri=YOUR_REDIRECT_URI`.
* Send it as a POST request.

For example, with cURL:

```bash
curl --request POST \
  --url 'https://<YOUR_AUTHGEAR_ENDPOINT>/oauth2/token' \
  --header 'content-type: application/x-www-form-urlencoded' \
  --data grant_type=authorization_code \
  --data code={YOUR_AUTHORIZATION_CODE} \
  --data redirect_uri={YOUR_REDIRECT_URI} \
  --data 'client_id={YOUR_CLIENT_ID}' \
  --data client_secret={YOUR_CLIENT_SECRET} \
  --data scope=openid
```

**Step 2: Make a request to the Userinfo endpoint**

Call the UserInfo endpoint with the **JWT access token** in the `Authorization` header, using the `Bearer` scheme.

```bash
curl -X GET \
  -H "Authorization: Bearer ACCESS_TOKEN" \
  https://<YOUR_AUTHGEAR_ENDPOINT>/oauth2/userinfo

```

In Postman, set the Authorization type to OAuth 2.0 and fill in the details it needs to get an authorization code and an access token. Postman then uses the token to call the UserInfo endpoint:

![](<../../.gitbook/assets/image (19).png>)

</details>

For every field in the UserInfo response, see the [UserInfo reference](../../reference/apis/oauth-2.0-and-openid-connect-oidc/userinfo.md).

### 5. Embed User Profiles into the JWT Access Token

With Authgear hooks, you can add a user's standard and custom attributes to the JSON Web Token (JWT) access token. Your client can then read them from the token without calling the UserInfo endpoint.

To learn how, see [Add custom fields to a JWT Access Token](add-custom-fields-to-a-jwt-access-token.md).
