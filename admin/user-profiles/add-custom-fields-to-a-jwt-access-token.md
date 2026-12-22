---
description: >-
  Learn how to add custom attributes to a JWT Access Token or ID Token using
  Authgear
---

# Add custom fields to a JWT Access Token or ID Token

A JWT (JSON Web Token) carries information as a signed JSON object, so the receiver can verify and trust it. Authgear lets you add your own fields to JWT access tokens and ID tokens.

This guide shows how to add [User Profile](README.md) attributes to the payload of an access token or ID token, using TypeScript [Hooks](../../customization/events-hooks/). See the [default fields of a JWT access token](../../reference/tokens/jwt-access-token.md) for what a token contains without them.

{% hint style="info" %}
To add attributes of your own to User Profiles, see [Custom Attributes](profile-custom-attributes.md).
{% endhint %}

## Prerequisites

* **An Authgear account:** If you don't have one, [create it for free](https://accounts.portal.authgear.com/signup).
* **A registered application:** You need an [application](../../get-started/single-page-app/website.md#setup-application-in-authgear) (client) in Authgear.

## Add fields to access tokens

### Issue JWT access tokens for your application

1. Log in to the [Authgear Portal](https://portal.authgear.com/).
2. Go to **Applications** > **Client Applications** and select your application.
3. On the **Settings** tab, find the **Access Token** section.
4. Turn on **Issue JWT as access token**, then click **Save**.

<figure><img src="../../.gitbook/assets/user-profile-jwt-access-token.png" alt="The Access Token section with Issue JWT as access token turned on" width="563"><figcaption></figcaption></figure>

### Create a hook

A [blocking event](../../customization/events-hooks/blocking-events.md) lets a hook change what Authgear is about to do. The `oidc.jwt.pre_create` event happens just before Authgear issues a JWT access token, so a hook on it can add fields to the token.

1. Go to **Advanced** > **Hooks**.
2. On the **Blocking Events** tab, click **Add**.
3. Under **Event**, select `oidc.jwt.pre_create`. Set **Type** to **TypeScript**, then click **Edit**.

<figure><img src="../../.gitbook/assets/user-profile-jwt-hook.png" alt="A blocking hook for oidc.jwt.pre_create with the TypeScript type"><figcaption></figcaption></figure>

4. Replace the script in the editor with the following:

```typescript
import { EventOIDCJWTPreCreate, EventOIDCJWTPreCreateHookResponse } from "https://raw.githubusercontent.com/authgear/authgear_deno_hook/v3.1.0/mod.ts";

export default async function (e: EventOIDCJWTPreCreate): Promise<EventOIDCJWTPreCreateHookResponse> {
  return {
    is_allowed: true,
    mutations: {
      jwt: {
        payload: {
          ...e.payload.jwt.payload,
          standard_attributes: e.payload.user.standard_attributes,
          custom_attributes: e.payload.user.custom_attributes,
        },
      },
    },
  };
}
```

5. Click **Finish Editing**, then **Save**.

The script imports the types `EventOIDCJWTPreCreate` and `EventOIDCJWTPreCreateHookResponse` from the [Authgear Deno hook library](https://github.com/authgear/authgear_deno_hook). It keeps the token's existing payload and adds the user's [standard attributes](user-profile.md#standard-attributes) (`e.payload.user.standard_attributes`) and [custom attributes](profile-custom-attributes.md) (`e.payload.user.custom_attributes`).

### Check the fields in the token

To check the new fields, [decode the JWT](../../get-started/backend-api/jwt.md) on your server and read its payload. If your application is an OIDC client, you can also get a token by hand, as below.

<details>

<summary>Get and decode an access token with an OIDC client</summary>

This part gets an access token through the OAuth endpoints and checks that the new fields are in it. It needs an application created with the **Other OIDC/SAML compatible** framework.

**Step 1: Find the client details**

Open your application in **Applications** > **Client Applications**. The **Quick Start** tab shows the **Client ID**, **Client Secret Key**, **Login Endpoint** and **Token Endpoint**. You will use them in the next steps.

<figure><img src="../../.gitbook/assets/user-profile-jwt-app.png" alt="The Quick Start tab with the client ID, client secret and endpoints"><figcaption></figcaption></figure>

On the **Settings** tab, add the URI the user should return to under **Authorized Redirect URIs**.

**Step 2: Build the authorization URL**

```
https://<YOUR_AUTHGEAR_ENDPOINT>/oauth2/authorize?client_id=<YOUR_CLIENT_ID>&response_type=code&scope=openid&redirect_uri=<YOUR_REDIRECT_URI>
```

Replace `<YOUR_AUTHGEAR_ENDPOINT>` with your project's endpoint, `<YOUR_CLIENT_ID>` with the application's Client ID, and `<YOUR_REDIRECT_URI>` with one of its authorized redirect URIs, URL-encoded.

**Step 3: Sign in**

Open the URL in a browser and sign in as the user whose token you want. Authgear then sends the browser to your redirect URI with an authorization code in the `code` query parameter:

```
<YOUR_REDIRECT_URI>?code=<AUTHORIZATION_CODE>
```

**Step 4: Exchange the code for tokens**

Send the code to the token endpoint:

```bash
curl --request POST \
  --url 'https://<YOUR_AUTHGEAR_ENDPOINT>/oauth2/token' \
  --header 'content-type: application/x-www-form-urlencoded' \
  --data grant_type=authorization_code \
  --data code=<AUTHORIZATION_CODE> \
  --data redirect_uri=<YOUR_REDIRECT_URI> \
  --data client_id=<YOUR_CLIENT_ID> \
  --data client_secret=<YOUR_CLIENT_SECRET>
```

The response contains `access_token` and `id_token`.

**Step 5: Decode the access token**

Paste the access token into the [JWT Debugger](https://www.authgear.com/tools/jwt-jwe-debugger/). The payload now includes `standard_attributes` and `custom_attributes`:

```json
{
  "aud": ["https://my-project.authgear.cloud"],
  "auth_time": 1797945613,
  "client_id": "3fc6c71e7f501df3",
  "custom_attributes": {
    "city": "Mountain View",
    "country": "United States",
    "timezone": "America/Los_Angeles"
  },
  "exp": 1797947805,
  "https://authgear.com/claims/user/can_reauthenticate": true,
  "https://authgear.com/claims/user/is_anonymous": false,
  "https://authgear.com/claims/user/is_verified": false,
  "https://authgear.com/claims/user/roles": [],
  "iat": 1797946005,
  "iss": "https://my-project.authgear.cloud",
  "jti": "bab8f9e515383bbe60d2e1e6c8f92209114cf65b50739c4ec5ab1b343db686b5",
  "scope": "openid",
  "standard_attributes": {
    "email": "jane.doe@example.com",
    "email_verified": false,
    "family_name": "Doe",
    "given_name": "Jane",
    "updated_at": 1797945464
  },
  "sub": "3c754b6f-27ae-4228-ad66-0589e74df848"
}
```

</details>

## Add fields to ID tokens

The `oidc.id_token.pre_create` event happens just before Authgear issues an ID token, so a hook on it can add fields to the ID token.

1. Go to **Advanced** > **Hooks**.
2. On the **Blocking Events** tab, click **Add**.
3. Under **Event**, select `oidc.id_token.pre_create`. Set **Type** to **TypeScript**, then click **Edit**.

<figure><img src="../../.gitbook/assets/user-profile-id-token-hook.png" alt="A blocking hook for oidc.id_token.pre_create with the TypeScript type"><figcaption></figcaption></figure>

4. Replace the script in the editor with the following:

```typescript
import { EventOIDCIDTokenPreCreate, EventOIDCIDTokenPreCreateHookResponse } from "https://raw.githubusercontent.com/authgear/authgear_deno_hook/v3.1.0/mod.ts";

export default async function (e: EventOIDCIDTokenPreCreate): Promise<EventOIDCIDTokenPreCreateHookResponse> {
  return {
    is_allowed: true,
    mutations: {
      id_token: {
        payload: {
          ...e.payload.id_token.payload,
          custom_attributes: e.payload.user.custom_attributes,
        },
      },
    },
  };
}
```

5. Click **Finish Editing**, then **Save**.

The script keeps the ID token's existing payload and adds the user's [custom attributes](profile-custom-attributes.md) (`e.payload.user.custom_attributes`). To check it, follow the steps above and decode the `id_token` from the token response instead of the access token.
