---
description: >-
  Let users reset their password in your Custom UI, with a code or a link sent
  by email, SMS or WhatsApp.
---

# Account Recovery with Custom UI

When a user forgets their password, your Custom UI can run the account recovery flow of the Authentication Flow API: find the account, send a code or a link, and set a new password.

If you are new to building a Custom UI, read the [Authentication Flow API](authentication-flow-api.md) overview first.

## Prerequisites

* Custom UI is enabled for your project. [Contact us](https://www.authgear.com/talk-with-us) to enable Custom UI.
* Your Custom UI already runs the [Authentication Flow API](authentication-flow-api.md) for sign-in.

## How it works

The default account recovery flow has four steps:

1. `identify`: the user enters the email address or phone number of their account.
2. `select_destination`: the user chooses where to receive the code.
3. `verify_account_recovery_code`: the user proves they received it.
4. `reset_password`: the user sets a new password.

How the user gets through step 3 depends on what Authgear sends:

| | Code | Link |
|---|---|---|
| **Sent by** | SMS, WhatsApp or email | Email |
| **The user** | Types the 6-digit code into your page | Clicks a link that opens your reset page |
| **Your UI passes the code** | With the flow's `state_token` | Without a `state_token`, which starts a new flow |
| **After the reset** | Redirect to `finish_redirect_uri` to return to the app | Tell the user to sign in again |

A link may be opened on another device that has never seen the flow, so the reset page only has the code. The new flow it starts is not tied to the app's sign-in request, so it cannot return the user to your application.

## Step 1: Choose code or link

1. In the Authgear Portal, go to **Authentication** > **Login Methods**.
2. In the password settings, set **Reset password with email by** to **Link** or **One-time password (OTP)**, and **Reset password with phone by** to the channels you want.
3. Click **Save**.

To change the messages, edit the reset password templates under **Branding** > **Email/SMS Templates**.

If you use links, go to **Advanced** > **Edit Config** and add the URL of your reset page under the `ui` section:

```yaml
ui:
  custom_ui_endpoints:
    account_recovery: "https://ui.example.com/reset"
```

Reset links then point to this page, with the code added as a query parameter, for example `https://ui.example.com/reset?code=M6CGA4WV6M9XTXNWFYFHRQDWF6VFR7K4`. This applies to every application in the project, including those with their own Custom UI URI.

## Step 2: Start the flow

Link to your forgot password page from your sign-in page, and keep the query string your Custom UI received from Authgear, such as `client_id` and `x_ref`. Pass it on when you create the flow, so that the flow can return the user to your application at the end:

```http
POST /api/v1/authentication_flows?client_id=...&x_ref=...
Content-Type: application/json

{
    "type": "account_recovery",
    "name": "default"
}
```

The flow starts at the `identify` step. Pass the user's email address or phone number:

```json
{
    "state_token": "authflowstate_blahblahblah",
    "input": {
        "identification": "email",
        "login_id": "johndoe@example.com"
    }
}
```

For a phone number, use `"identification": "phone"` and the number in E.164 format, such as `+85298765432`.

## Step 3: Select where to send it

The `select_destination` step lists where Authgear can send the code:

```json
{
    "result": {
        "state_token": "authflowstate_blahblahblah",
        "type": "account_recovery",
        "name": "default",
        "action": {
            "type": "select_destination",
            "data": {
                "type": "account_recovery_select_destination_data",
                "options": [
                    {
                        "masked_display_name": "+8529876****",
                        "channel": "sms",
                        "otp_form": "code"
                    },
                    {
                        "masked_display_name": "john****@example.com",
                        "channel": "email",
                        "otp_form": "link"
                    }
                ]
            }
        }
    }
}
```

Show the options, and pass the position of the chosen one:

```json
{
    "state_token": "authflowstate_blahblahblah",
    "input": {
        "index": 1
    }
}
```

The response is the `verify_account_recovery_code` step, with the chosen `channel` and `otp_form`.

## Step 4a: Verify a code

When `otp_form` is `code`, show a code input and a resend button that is enabled after `can_resend_at`. Pass the code the user enters, with the `state_token`:

```json
{
    "state_token": "authflowstate_blahblahblah",
    "input": {
        "account_recovery_code": "123456"
    }
}
```

To resend, pass `{"resend": true}` instead.

## Step 4b: Verify a link

When `otp_form` is `link`, show "We sent a reset link to `masked_display_name`". Nothing else happens on this page.

On your reset page, read `code` from the URL and pass it as `account_recovery_code`, **without** a `state_token`:

```http
POST /api/v1/authentication_flows/states/input
Content-Type: application/json

{
    "input": {
        "account_recovery_code": "M6CGA4WV6M9XTXNWFYFHRQDWF6VFR7K4"
    }
}
```

The response is the `reset_password` step of a new flow, with a new `state_token`. Use it for the next step.

## Step 5: Set the new password

The `reset_password` step includes the `password_policy`, which you can use to show the password requirements. Pass the new password:

```json
{
    "state_token": "authflowstate_blahblahblah",
    "input": {
        "new_password": "a.new.password.that.meets.the.policy"
    }
}
```

When the flow finishes:

* **Code:** redirect the user to `finish_redirect_uri` in the response. Authgear then continues the sign-in and returns the user to your application.
* **Link:** there is no `finish_redirect_uri`. Show "Your password has been reset" and a link to your sign-in page.

## Error handling

| `reason` | `code` | When | What to show |
|---|---|---|---|
| `PasswordResetFailed` | 400 | The code is wrong or expired (`info.cause.kind` is `InvalidCode`), or has already been used (`UsedCode`). | For a code, "Incorrect code". For a link, "This link is invalid, used or expired." with a way to request a new one. |
| `PasswordPolicyViolated` | 400 | The new password does not meet the password policy. | The unmet requirements, and let the user try again. |
