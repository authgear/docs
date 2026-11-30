---
description: >-
  Let users sign in by clicking a link in their email, with your Custom UI
  handling both the waiting screen and the link.
---

# Login Link with Custom UI

A login link is an email one-time password sent as a URL instead of a 6-digit code. The user clicks the link, on any device, and the sign-in continues on the device where it started.

To support login links, your Custom UI needs two pages:

* **The sign-in page** that runs the authentication flow. It shows "Check your email" and waits.
* **The approval page** that the link opens. It asks the user to confirm the sign-in.

If you are new to building a Custom UI, read the [Authentication Flow API](authentication-flow-api.md) overview first.

## Prerequisites

* Custom UI is enabled for your project. [Contact us](https://www.authgear.com/talk-with-us) to enable Custom UI.
* Your sign-in page already runs the [Authentication Flow API](authentication-flow-api.md).

## How it works

```mermaid
sequenceDiagram
    participant S as Sign-in page
    participant A as Authgear
    participant E as Approval page
    S->>A: Choose email login
    A-->>S: otp_form: link, can_check: false
    A->>E: Email with https://ui.example.com/login-link?code=...
    E->>A: POST /api/v1/login_link/inspect
    Note over E: The user clicks Approve
    E->>A: POST /api/v1/login_link/approve
    A-->>S: {"kind": "refresh"} over websocket
    S->>A: Get state: can_check: true
    S->>A: Input {"check": true}
    A-->>S: Next step
```

A few things to know before you build:

* **The two pages do not share a flow.** The approval page may be opened on a phone that has never seen the flow, so it gets only the `code` from the link URL. It never has a `state_token`.
* **Approving and completing are separate.** Approving marks the link as approved. The sign-in page then completes the step with `{"check": true}`, and only then is the link used up. Approving an already approved link succeeds again.
* **Never approve on page load.** Email security scanners open links automatically. If your approval page approved on load, every scanned link would sign someone in. Approve only after the user clicks a button.
* **Signup still sends a code.** Login links are sent when signing in with email OTP, and when setting up email OTP for an unverified email address. The `verify` step of a signup flow always sends a 6-digit code, so keep a code screen for it.

## Step 1: Turn on login links

1. In the Authgear Portal, go to **Authentication** > **Login Methods**.
2. Choose **Email** with **Passwordless**.
3. Under **Verification** > **Email**, set **Verify email by** to **Login link**.
4. Click **Save**.

A login link is valid for 20 minutes. To change the email, edit the **Passwordless via Email** templates under **Branding** > **Email/SMS Templates**.

## Step 2: Set your approval page

In the Authgear Portal, go to **Advanced** > **Edit Config** and add the URL of your approval page under the `ui` section:

```yaml
ui:
  custom_ui_endpoints:
    login_link: "https://ui.example.com/login-link"
```

Login links now point to this page, with the code added as a query parameter, for example `https://ui.example.com/login-link?code=M6CGA4WV6M9XTXNWFYFHRQDWF6VFR7K4`. This applies to every application in the project, including those with their own Custom UI URI.

## Step 3: Show the waiting screen

When the user chooses email OTP in the `authenticate` step, the response looks like this:

```json
{
    "result": {
        "state_token": "authflowstate_blahblahblah",
        "type": "login",
        "name": "default",
        "action": {
            "type": "authenticate",
            "authentication": "primary_oob_otp_email",
            "data": {
                "type": "verify_oob_otp_data",
                "channel": "email",
                "otp_form": "link",
                "websocket_url": "wss://auth.example.com/api/v1/authentication_flows/ws?channel=ws_...",
                "masked_claim_value": "john******@example.com",
                "code_length": 32,
                "can_resend_at": "2023-09-21T00:00:00+08:00",
                "can_check": false,
                "failed_attempt_rate_limit_exceeded": false
            }
        }
    }
}
```

When `otp_form` is `link`, show "We sent a login link to `masked_claim_value`" instead of a code input. You can ignore `code_length`, because the user never types the code.

To offer a resend, enable a button after `can_resend_at` and pass:

```json
{
    "resend": true
}
```

A resend makes the earlier link invalid.

## Step 4: Wait for approval

Find out when the user has approved the link in either of these ways. We recommend using both:

* **Websocket:** connect to `websocket_url`. When you receive `{"kind": "refresh"}`, [retrieve the state again](authentication-flow-api.md).
* **Polling:** retrieve the state every few seconds, or when the user clicks a button such as "I've clicked the link".

Once the state has `can_check: true`, complete the step:

```json
{
    "check": true
}
```

The flow then continues to its next step as usual.

{% hint style="warning" %}
Pass `{"check": true}` only when `can_check` is `true`. Before the link is approved, the input fails with `InvalidCredentials` and counts as a failed attempt. Too many failed attempts invalidate the link.
{% endhint %}

## Step 5: Build the approval page

The approval page reads `code` from its URL and calls two endpoints on your Authgear endpoint. Both take the same body and return `{"result": {}}` on success:

| Endpoint | What it does |
|---|---|
| `POST /api/v1/login_link/inspect` | Checks the link can still be approved. It does not approve it. |
| `POST /api/v1/login_link/approve` | Approves the link and notifies the sign-in page. |

```html
<p id="status">Checking your link...</p>
<button id="approve" hidden>Sign in</button>

<script>
  const AUTHGEAR_ENDPOINT = "https://auth.example.com";
  const code = new URLSearchParams(window.location.search).get("code");

  function call(path) {
    return fetch(AUTHGEAR_ENDPOINT + path, {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ code }),
    });
  }

  const status = document.getElementById("status");
  const button = document.getElementById("approve");

  // On load: inspect only, never approve.
  call("/api/v1/login_link/inspect").then((resp) => {
    if (resp.ok) {
      status.textContent = "Do you want to sign in?";
      button.hidden = false;
    } else {
      status.textContent = "This link is invalid, used or expired.";
    }
  });

  button.addEventListener("click", async () => {
    const resp = await call("/api/v1/login_link/approve");
    button.hidden = true;
    status.textContent = resp.ok
      ? "You're signed in. Go back to the device where you started."
      : "This link is invalid, used or expired.";
  });
</script>
```

Authgear allows cross-origin requests from your approval page's origin, so no extra CORS setup is needed.

## Error handling

Both endpoints return these errors:

| `reason` | `code` | When | What to show |
|---|---|---|---|
| `InvalidOTPCode` | 403 | The link does not exist, has expired, has been used, or was replaced by a resent link. | "This link is invalid, used or expired." |
| `RateLimited` | 429 | Too many attempts from this IP address, or too many failed attempts on this link. | "Too many attempts. Try again later." |
| `TooManyRequest` | 429 | Too many Authentication Flow API requests from this IP address. | "Too many attempts. Try again later." |

## When the link is not sent

The sign-in page gets `otp_form: code` instead of `link` when:

* **Verify email by** is set to **6-digit OTP** in the Portal.
* The step is the `verify` step of a signup flow.
* The user chose SMS or WhatsApp instead of email.
