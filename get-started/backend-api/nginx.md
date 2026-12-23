---
description: >-
  Authenticate the incoming HTTP requests by forwarding Authentication to
  Authgear Resolver Endpoint
---

# Forward Authentication to Authgear Resolver Endpoint

In this section, we will explain how to set up a reverse proxy in NGINX to protect your app server from unauthorized access with the Authgear resolver. You can forward the requests without the request body to the resolver endpoint. Authgear will look at the `Authorization` and `Cookie` in the HTTP header, verify the token, and respond with `X-Authgear-` headers for session validity, the user id...etc.

If you use a popular reverse proxy on your deployment, such as [NGINX](https://www.nginx.com/), [Traefik](https://traefik.io/traefik/), or API Gateways such as [Apache APISIX](https://apisix.apache.org/), you can configure it with a few simple lines of forward auth config. Your backend should read the returned headers to determine the identity of the user of the HTTP request.

You can also use the forward authentication features of the other popular reverse proxy. e.g.

* [Traefik ForwardAuth middleware](https://doc.traefik.io/traefik/v2.0/middlewares/forwardauth/)

## Authgear Resolver Endpoint

Authgear provides an endpoint for forward authentication. Subrequests should be made to the following endpoint for authentication.

`https://<your_app_endpoint>/_resolver/resolve`

## How Forward Authentication Works

![](../../.gitbook/assets/how-forward-authentication-works.png)

1. After the user is logged in, send an application request to your server from the client app with access token/cookies.
2. Set up a reverse proxy in your infrastructure to authenticate HTTP requests. The reverse proxy will forward the incoming HTTP requests without the request body to the Authgear Resolver Endpoint.
3. Authgear resolver parses the access token and returns HTTP headers including the user login state. The headers are starting with `x-authgear-`.
4. You have to instruct your reverse proxy to include those extra headers, before forwarding the request to your backend server.
5. Your backend server looks at the headers and responds to the client app accordingly. e.g. Returns the user's content or HTTP 401 if the user is not logged in.

{% hint style="warning" %}
The resolver always responds with HTTP 200, even when the request has no session or an invalid one, so the reverse proxy forwards every request. Your backend must reject any request where `x-authgear-session-valid` is not exactly `true`.

Your backend must be reachable only through the reverse proxy, and the proxy must set every `x-authgear-*` header that your backend reads. Otherwise a client can send its own `x-authgear-*` headers, for example `x-authgear-user-roles: admin`.
{% endhint %}

There are so many reverse proxies available in the wild. So here we are going to illustrate the idea of using Nginx as the reverse proxy.

## Using Nginx as the reverse proxy

We will use the module `auth_request` in NGINX. The module is not built by default, it should be enabled with the `--with-http_auth_request_module`configuration parameter.

Run this command and verify that the output includes `--with-http_auth_request_module`:

```bash
$ nginx -V 2>&1 | grep -- 'http_auth_request_module'
```

The trick here is to declare an internal `location` and use `auth_request` to initiate a subrequest to the resolved endpoint.

### Example configuration

```
server {
  # Use variable in proxy_pass with resolver to respect DNS TTL.
  # Note that /etc/hosts and /etc/resolv.conf are NOT consulted if resolver is used.
  # See https://www.nginx.com/blog/dns-service-discovery-nginx-plus/
  resolver 8.8.8.8;
  
  # Location that requires request authentication
  location / {
    set $backend http://www.mycompany.com;
    proxy_pass $backend;
    proxy_set_header Host $host;
    # Specify the auth_request directive to initiate subrequests to the to the internal location.
    # This corresponds to the Step 2.
    auth_request /_auth;

    # Copy the `x-authgear-*` headers from the response of the subrequest to Nginx variables.
    # This corresponds to the Step 3.
    auth_request_set $x_authgear_session_valid $upstream_http_x_authgear_session_valid;
    auth_request_set $x_authgear_user_id $upstream_http_x_authgear_user_id;
    auth_request_set $x_authgear_user_anonymous $upstream_http_x_authgear_user_anonymous;
    auth_request_set $x_authgear_user_verified $upstream_http_x_authgear_user_verified;
    auth_request_set $x_authgear_user_roles $upstream_http_x_authgear_user_roles;
    auth_request_set $x_authgear_user_can_reauthenticate $upstream_http_x_authgear_user_can_reauthenticate;
    auth_request_set $x_authgear_session_amr $upstream_http_x_authgear_session_amr;
    auth_request_set $x_authgear_session_authenticated_at $upstream_http_x_authgear_session_authenticated_at;

    # Include the headers in the request that will be sent to your backend server.
    # This overwrites any `x-authgear-*` header sent by the client. An empty value
    # removes the header, so a client cannot forge one.
    # This corresponds to the Step 4.
    proxy_set_header x-authgear-session-valid $x_authgear_session_valid;
    proxy_set_header x-authgear-user-id $x_authgear_user_id;
    proxy_set_header x-authgear-user-anonymous $x_authgear_user_anonymous;
    proxy_set_header x-authgear-user-verified $x_authgear_user_verified;
    proxy_set_header x-authgear-user-roles $x_authgear_user_roles;
    proxy_set_header x-authgear-user-can-reauthenticate $x_authgear_user_can_reauthenticate;
    proxy_set_header x-authgear-session-amr $x_authgear_session_amr;
    proxy_set_header x-authgear-session-authenticated-at $x_authgear_session_authenticated_at;

    # Your backend must reject the request unless x-authgear-session-valid is "true".
    # This corresponds to the Step 5.
  }

  location = /_auth {
    # Set this location for internal use only
    internal;
    # Replace <YOUR_AUTHGEAR_ENDPOINT> with your authgear endpoint.
    # For example, https://example.authgear.cloud
    set $resolver <YOUR_AUTHGEAR_ENDPOINT>/_resolver/resolve;
    proxy_pass $resolver;
    # Set the host so that authgear knows which app is calling the resolver endpoint
    # Replace <YOUR_AUTHGEAR_ENDPOINT_HOST> with the host of your authgear endpoint.
    # For example, example.authgear.cloud
    proxy_set_header Host <YOUR_AUTHGEAR_ENDPOINT_HOST>;
    # The body is supposed to be consumed by your backend server.
    # Pass only the headers to the resolver
    proxy_pass_request_body off;
    proxy_set_header Content-Length "";
    # Send SNI to your https Authgear endpoint.
    proxy_ssl_server_name on;
  }
}
```

If your backend reads an `x-authgear-*` header that is not in this example, add both an `auth_request_set` and a `proxy_set_header` line for it. A header that NGINX does not set reaches your backend exactly as the client sent it.

{% hint style="info" %}
See docs for `auth_request` in NGINX for more details. [http://nginx.org/en/docs/http/ngx\_http\_auth\_request\_module.html](http://nginx.org/en/docs/http/ngx_http_auth_request_module.html)
{% endhint %}

## Read the headers in your backend

Your backend trusts the `x-authgear-*` headers only because the reverse proxy sets them. For example, in an Express app:

```javascript
function requireAuthgearSession(req, res, next) {
  // The resolver always responds 200, so check the session explicitly.
  if (req.get("x-authgear-session-valid") !== "true") {
    res.sendStatus(401);
    return;
  }
  req.user = {
    id: req.get("x-authgear-user-id"),
    isAnonymous: req.get("x-authgear-user-anonymous") === "true",
    isVerified: req.get("x-authgear-user-verified") === "true",
    // Comma-separated role keys; absent when the user has no roles.
    roles: (req.get("x-authgear-user-roles") ?? "").split(",").filter(Boolean),
  };
  next();
}
```

## Optimizing the performance

If the reverse proxy, Authgear, and your backend server are in different regions, authenticating every request could result in a huge downgrade in the performance.

You may consider enabling caching.

```
http {
  # ...
  proxy_cache_path /tmp/cache keys_zone=auth_cache:10m;

  # The server block.
  server {
    # ...
    location = /_auth {
      # ...
      proxy_cache auth_cache;
      proxy_cache_key "$cookie_session|$http_authorization";
      proxy_cache_valid 200 10m;  # Adjust cache duration as desired.
    }
  }
}
```

## Reference on the headers

The resolver responds with these headers:

| Header | Value |
| --- | --- |
| `x-authgear-session-valid` | `true` for a valid session or access token, `false` for an invalid or expired one. Absent when the request has no session cookie and no `Authorization` header |
| `x-authgear-user-id` | The user ID |
| `x-authgear-user-anonymous` | `true` or `false` |
| `x-authgear-user-verified` | `true` or `false` |
| `x-authgear-user-can-reauthenticate` | `true` or `false` |
| `x-authgear-user-roles` | Comma-separated role keys, for example `admin,editor`. Absent when the user has no roles |
| `x-authgear-session-amr` | Space-separated authentication methods, for example `pwd otp` |
| `x-authgear-session-authenticated-at` | The time of the last authentication, in Unix seconds |

See the list of `x-authgear-` headers in the specs: [https://github.com/authgear/authgear-server/blob/master/docs/specs/api-resolver.md](https://github.com/authgear/authgear-server/blob/master/docs/specs/api-resolver.md)
