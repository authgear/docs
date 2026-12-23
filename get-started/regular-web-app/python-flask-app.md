---
description: Authentication for a Python web application
---

# Python Flask App

This guide demonstrates how to add authentication with Authgear to a Python web application built with the [Flask](https://palletsprojects.com/p/flask/) framework using the [Authlib](https://authlib.org/) OAuth library. The full source code for this sample project can be found on the [GitHub repo](https://github.com/authgear/authgear-example-python-flask).

### Learning objectives

You will learn the following:

* How to create an app on Authgear.
* How to enable Email-based login.
* Add sign-up and login features to the Flask app.

### **Prerequisites**

Before you begin, you'll need the following:

* A **free Authgear account**. [Sign up](https://accounts.portal.authgear.com/signup) if you don't have one already.
* Make sure that [Python](https://www.python.org/downloads/) 3.11 or above is installed on your machine.
* Download and Install [Pip](https://pip.pypa.io/en/stable/installation/) to manage project packages.

### Part 1: Configure Authgear

To use Authgear services, you’ll need an application set up in the [Authgear Portal](https://portal.authgear.com/). This setup allows users in Authgear to sign in to the Flask application automatically once they are authenticated by Authgear.

#### Step 1: Configure an application

Log in to the [Authgear Portal](https://portal.authgear.com/) and select your project. Go to **Applications** > **Client Applications** in the sidebar, then click **Add Application**.

<figure><img src="../../.gitbook/assets/portal-client-applications.jpg" alt="Client Applications page in the Authgear Portal"><figcaption><p>Client Applications</p></figcaption></figure>

On the **New Application** page, enter a **Name** (for example, "My App") and select the **Python (Flask)** card under **Website**. Under **How does your backend authenticate users with Authgear?**, keep **OIDC tokens (recommended)** selected. Then click **Create application**.

<figure><img src="../../.gitbook/assets/portal-new-app-flask.jpg" alt="New Application page with the Python (Flask) card selected"><figcaption><p>Select Python (Flask)</p></figcaption></figure>

Every application in Authgear has a unique client ID that the Flask app uses to call Authgear through the Authlib library. The application opens on the **Quick Start** tab. Open the **Settings** tab and record these values for the Flask app config in Part 2:

* **Endpoint**, in the **Basic Info** section (for example, `https://example-auth.authgear.cloud`)
* **Client ID**, in the **Basic Info** section
* **Client Secret**, in the **Client Secrets** section. Click **Reveal** if it is hidden.

#### Step 2: Configure **Redirect URI**

An **Authorized Redirect URI** of your application is the URL that Authgear will redirect to after the user has authenticated in the Authgear to complete the authentication process. In our case, the Flask app runs at [http://localhost:3000](http://localhost:3000) and receives the user at its `/callback` route.

On the **Settings** tab, go to the **URIs** section. Under **Authorized Redirect URIs**, replace the default `http://localhost/after-authentication` with `http://localhost:3000/callback`. If this URI is not set, users will not be returned to your application after they log in. Under **Post Logout Redirect URIs**, add `http://localhost:3000/` so Authgear can send users back to the home page after they log out. Then click **Save**.

<figure><img src="../../.gitbook/assets/portal-settings-uris-web.jpg" alt="URIs section of the application settings"><figcaption><p>Authorized Redirect URIs</p></figcaption></figure>

#### Step 3: Choose a Login method

After you create the **Authgear app**, you choose how users need to **authenticate on the login page**. In the Portal sidebar, go to **Authentication** > **Login Methods**. You can choose a login method such as email, mobile, social login, username, or a custom method. For this demo, select **Email** and then **Passwordless**. Users register and log in with their email address. They receive a one-time password (OTP) by email and enter the code to use the app.

<figure><img src="../../.gitbook/assets/image (36).png" alt=""><figcaption></figcaption></figure>

### Part 2: **Create a Flask application**

Next, create a Flask application with a single page and routes for home, callback, login, and logout flows.

#### Step 1: Configure an .env file <a href="#configure-your-env-file" id="configure-your-env-file"></a>

Start with creating a `requirements.txt` file in your project directory:

```
flask==3.1.3
python-dotenv==1.2.4
authlib==1.10.0
requests==2.34.2
flask-session==0.8.0
cachelib==0.17.2
```

Run `pip install -r requirements.txt` from your command-line interface to make these dependencies available to the Python project.

#### Step 2: Setup the application <a href="#configure-your-env-file" id="configure-your-env-file"></a>

Create a `server.py` file in the project directory that contains application logic. Add the necessary libraries the application uses.

```python
import json
from os import environ as env
from urllib.parse import urlencode

from authlib.integrations.flask_client import OAuth
from cachelib.file import FileSystemCache
from dotenv import find_dotenv, load_dotenv
from flask import Flask, redirect, render_template, session, url_for
from flask_session import Session
```

Create a `.env` file in the project directory with the values from Part 1. Set `AUTHGEAR_DOMAIN` to your Authgear endpoint, including `https://`. `APP_SECRET_KEY` can be any random string. Flask uses it to sign the session cookie; generate one with `python -c "import secrets; print(secrets.token_urlsafe(32))"`.

```
AUTHGEAR_CLIENT_ID=<CLIENT_ID>
AUTHGEAR_CLIENT_SECRET=<CLIENT_SECRET>
AUTHGEAR_DOMAIN=https://<YOUR_AUTHGEAR_ENDPOINT>
APP_SECRET_KEY=<ANY_RANDOM_STRING>
```

Load the configuration `.env` file to use values such as `AUTHGEAR_CLIENT_ID`, `AUTHGEAR_CLIENT_SECRET`, `AUTHGEAR_DOMAIN` and `APP_SECRET_KEY` in the app, and create the Flask app:

```python
ENV_FILE = find_dotenv()
if ENV_FILE:
    load_dotenv(ENV_FILE)

app = Flask(__name__)
app.secret_key = env.get("APP_SECRET_KEY")
```

The session will hold the user's access, refresh and ID tokens. Flask's default session is a signed cookie that is not encrypted, so the browser could read the tokens in it. Store the session on the server with Flask-Session instead. The browser then gets only a random session ID:

```python
# Keep the session, and the tokens in it, on the server. The browser only
# gets a random session ID, so it cannot read the tokens.
app.config.update(
    SESSION_TYPE="cachelib",
    SESSION_CACHELIB=FileSystemCache(cache_dir="flask_session", threshold=500),
    SESSION_COOKIE_HTTPONLY=True,
    SESSION_COOKIE_SAMESITE="Lax",
)
Session(app)
```

This stores sessions in a `flask_session` folder, which works for a single server. If you run several servers, use a shared store such as Redis.

Configure Authlib to handle the application's authentication with Authgear based on OIDC. `fetch_token` and `update_token` tell Authlib where the user's token is stored, so it can read it and save a refreshed one:

```python
def save_token(token, refresh_token=None, access_token=None):
    session["token"] = token


oauth = OAuth(app)

oauth.register(
    "authgear",
    client_id=env.get("AUTHGEAR_CLIENT_ID"),
    client_secret=env.get("AUTHGEAR_CLIENT_SECRET"),
    client_kwargs={
        "scope": "openid offline_access",
    },
    server_metadata_url=f'{env.get("AUTHGEAR_DOMAIN")}/.well-known/openid-configuration',
    # Authlib reads the stored token, refreshes it when it is about to expire,
    # and calls update_token so the refreshed token is saved.
    fetch_token=lambda: session.get("token"),
    update_token=save_token,
)
```

#### Step 3: Setup the application routes <a href="#setup-your-routes" id="setup-your-routes"></a>

When visitors to the app visit the `/login` route, they'll be redirected to Authgear to begin the authentication flow.

```python
@app.route("/login")
def login():
    return oauth.authgear.authorize_redirect(
        redirect_uri=url_for("callback", _external=True)
    )
```

Once users complete the login process using Authgear, they will be redirected back to the application's `/callback` route. This route ensures that the user's session is saved, so they won't need to log in again during subsequent visits.

```python
@app.route("/callback", methods=["GET", "POST"])
def callback():
    token = oauth.authgear.authorize_access_token()
    save_token(token)
    # Claims from the ID token, which Authlib has already validated.
    session["user"] = token["userinfo"]
    return redirect("/")
```

**Refresh Token**

Calling the `authorize_access_token()` method of the Flask Authlib package will include a refresh token in the token response, provided your Flask application has `offline_access` as one of the OAuth 2.0 scopes.

When you call an API through `oauth.authgear` (for example `oauth.authgear.get(...)`), Authlib reads the token with `fetch_token`. If the access token expires within 60 seconds, Authlib first gets a new one with the refresh token and passes it to `update_token`. Authlib does not store the refreshed token itself: without `update_token`, the new token is lost and every later request refreshes again.

The `/user` route uses the stored token to call Authgear's UserInfo endpoint:

```python
@app.route("/user")
def user():
    if "token" not in session:
        return redirect("/login")
    response = oauth.authgear.get(env.get("AUTHGEAR_DOMAIN") + "/oauth2/userinfo")
    profile = response.json()
    return json.dumps(profile, indent=4)
```

**Logout**

The route `/logout` manages the user's logout process from the application. It clears the user's session within the app, then redirects to Authgear's end session endpoint to end the Authgear session too. `id_token_hint` tells Authgear which session to end, so it logs the user out without asking. Authgear then sends users back to `post_logout_redirect_uri`, your home route (which we'll discuss shortly). It must be one of the **Post Logout Redirect URIs** you added in Part 1.

```python
@app.route("/logout")
def logout():
    id_token = session.get("token", {}).get("id_token")
    session.clear()
    # End the Authgear session too, then come back to the home page.
    params = {"post_logout_redirect_uri": url_for("home", _external=True)}
    if id_token:
        params["id_token_hint"] = id_token
    end_session = oauth.authgear.load_server_metadata()["end_session_endpoint"]
    return redirect(f"{end_session}?{urlencode(params)}")
```

The home route will either display the details of a logged-in user or provide an option for visitors to sign in.

```python
@app.route("/")
def home():
    user = session.get("user")
    return render_template(
        "home.html",
        user=user,
        pretty=json.dumps(user, indent=4),
    )
```

Finally, start the server on port 3000 when the file is run directly:

```python
if __name__ == "__main__":
    app.run(host="0.0.0.0", port=env.get("PORT", 3000))
```

#### Step 4: Add UI page <a href="#setup-your-routes" id="setup-your-routes"></a>

Create a new sub-directory in the project folder named `templates`, and create a file `home.html`.

{% raw %}
```html
<html>
  <head>
    <meta charset="utf-8" />
    <title>Authgear Flask Login Example</title>
  </head>
  <body>
    {% if user %}
    <h1>Welcome {{ user.email or user.sub }}!</h1>
    <p><a href="/user" id="qsUserBtn">Get UserInfo</a></p>
    <p><a href="/logout" id="qsLogoutBtn">Logout</a></p>
    <div><pre>{{pretty}}</pre></div>
    {% else %}
    <h1 id="profileDropDown">Welcome Guest</h1>
    <p><a href="/login" id="qsLoginBtn">Login</a></p>
    {% endif %}
  </body>
</html>
```
{% endraw %}

The page shows the user's email, or their user ID (`sub`) when they have no email, followed by the ID token claims.

#### Step 5: Run the application

Run the application from the project root directory:

`python server.py`

The application should now be accessible to open from a browser at [http://localhost:3000](http://localhost:3000/).

### Next steps

There is so much more you can do with Authgear. Explore other means of login methods such as using [Magic links](../../authentication-and-access/authentication/add-email-magic-link-login.md) in an email, [social logins](../../authentication-and-access/social-enterprise-login-providers/README.md), or [WhatsApp OTP](../../authentication-and-access/authentication/whatsapp-otp-login.md). For the current application, you can also [add more users](../../concepts/user-identity-and-authenticator.md) from the Authgear portal.
