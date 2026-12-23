---
description: >-
  Authenticate the incoming HTTP requests by validating JWT in your application
  server
---

# Validate JWT in your backend

In this section, we will go through how to decode the JWT token to obtain the currently logged-in user.

{% hint style="info" %}
Building with **NestJS**? The [`@authgear/nestjs`](nestjs.md) SDK provides a ready-made module, guard, and decorators so you don't have to wire up JWT validation by hand.
{% endhint %}

Before we start, make sure the option **Issue JWT as access token** is enabled in your Application settings in the Portal.

<figure><img src="../../.gitbook/assets/image (1) (1) (1) (1) (1) (1) (1).png" alt="" width="375"><figcaption><p>Enable this option in application settings in the portal</p></figcaption></figure>

With the **Issue JWT as access token** option turned on in your application, Authgear will issue JWT as access tokens. The incoming HTTP requests should include the access token in their `Authorization` headers. Without setting the reverse proxy, your backend server can use your Authgear **JWKS** to verify the request and decode user information from the JWT access token.

## Payload of the JWT access token

See the claims in the access token in this reference: [jwt-access-token.md](../../reference/tokens/jwt-access-token.md "mention"). Learn more about [add-custom-fields-to-a-jwt-access-token.md](../../admin/user-profiles/add-custom-fields-to-a-jwt-access-token.md "mention") for adding claims into the JWT.

## Find the JSON Web Key Sets (JWKS) endpoint

This Discovery endpoint serves as a JSON document containing the OpenID Connect configuration of your app. It includes the authorization endpoint, the token endpoint, and the JWKS endpoint.

`https://<YOUR_AUTHGEAR_ENDPOINT>/.well-known/openid-configuration`

The JSON Web Key Sets (JWKS) endpoint can be found in `jwks_uri` in the configuration.

**OpenID Connect Configuration JSON Example**

Here is [an example of how it looks](https://accounts.portal.authgear.com/.well-known/openid-configuration).

```json
{
    "issuer": "https://project-id.authgear.cloud",
    "authorization_endpoint": "https://project-id.authgear.cloud/oauth2/authorize",
    "jwks_uri": "https://project-id.authgear.cloud/oauth2/jwks", // the JWKS endpoint
    ...
}
```

## Decode user from an access token

Your backend must check all of the following, and respond with HTTP 401 if any check fails:

* The `Authorization` header is `Bearer <access_token>`.
* The signature is valid. Authgear signs access tokens with RS256. Pick the key by the token's `kid` from your JWKS, and cache the keys instead of fetching them on every request.
* `iss` is your Authgear endpoint, for example `https://myapp.authgear.cloud`.
* `aud` contains your Authgear endpoint. The client ID of your application is in the `client_id` claim, not in `aud`.
* `exp`: the token has not expired.

{% hint style="info" %}
If your frontend requests an access token for an [API resource](../m2m-applications.md) (for example with the `resource` option of the SDK), `aud` is the resource URI, such as `https://api.example.com`, instead of your Authgear endpoint. Validate `aud` against that URI. In the samples below, set `AUTHGEAR_AUDIENCE` to it.
{% endhint %}

The samples below read two environment variables:

* `AUTHGEAR_ENDPOINT`: your Authgear endpoint without a trailing slash, for example `https://myapp.authgear.cloud`.
* `AUTHGEAR_AUDIENCE` (optional): the expected `aud`. Defaults to `AUTHGEAR_ENDPOINT`.

The user's roles are in the `https://authgear.com/claims/user/roles` claim, as an array of role keys.

{% tabs %}
{% tab title="Python" %}
**Step 1: Install packages**

```bash
pip install "PyJWT[crypto]>=2.10" flask
```

**Step 2: Verify the access token**

Create `authgear_auth.py`. `PyJWKClient` is created once, from the `jwks_uri` in the OpenID Connect configuration, and caches the keys. `require_auth` guards a Flask view and responds with HTTP 401 if the token is invalid.

```python
import functools
import json
import os
import urllib.request

import jwt
from flask import abort, g, request

AUTHGEAR_ENDPOINT = os.environ["AUTHGEAR_ENDPOINT"].rstrip("/")  # e.g. https://myapp.authgear.cloud
# The endpoint, or your API resource URI if the frontend requests a `resource`.
AUTHGEAR_AUDIENCE = os.environ.get("AUTHGEAR_AUDIENCE", AUTHGEAR_ENDPOINT)
ROLES_CLAIM = "https://authgear.com/claims/user/roles"


@functools.cache
def _jwks_client() -> jwt.PyJWKClient:
    with urllib.request.urlopen(AUTHGEAR_ENDPOINT + "/.well-known/openid-configuration") as r:
        jwks_uri = json.load(r)["jwks_uri"]
    # Caches the key set for 5 minutes; an unknown kid forces a refetch (at most every 30 s).
    return jwt.PyJWKClient(jwks_uri)


def verify_access_token(authorization: str | None) -> dict:
    """Return the claims of a valid Authgear access token; raise jwt.PyJWTError otherwise."""
    if not authorization or not authorization.startswith("Bearer "):
        raise jwt.InvalidTokenError("missing bearer token")
    token = authorization.removeprefix("Bearer ")
    if not token or " " in token:
        raise jwt.InvalidTokenError("malformed bearer token")
    key = _jwks_client().get_signing_key_from_jwt(token)
    return jwt.decode(
        token,
        key.key,
        algorithms=["RS256"],
        issuer=AUTHGEAR_ENDPOINT,
        audience=AUTHGEAR_AUDIENCE,
        options={"require": ["exp", "iat", "iss", "aud", "sub"]},
    )


def require_auth(view):
    @functools.wraps(view)
    def wrapper(*args, **kwargs):
        try:
            g.claims = verify_access_token(request.headers.get("Authorization"))
        except jwt.PyJWTError:
            abort(401)
        return view(*args, **kwargs)

    return wrapper
```

**Step 3: Protect a route**

Here we show an example of using the Flask web framework to guard a path.

```python
from flask import Flask, g

from authgear_auth import ROLES_CLAIM, require_auth

app = Flask(__name__)


@app.get("/api/me")
@require_auth
def me():
    return {"sub": g.claims["sub"], "roles": g.claims.get(ROLES_CLAIM, [])}
```

With FastAPI, reuse `verify_access_token` in a dependency instead:

```python
from typing import Annotated

import jwt
from fastapi import Depends, FastAPI, Header, HTTPException

from authgear_auth import ROLES_CLAIM, verify_access_token


def current_claims(authorization: Annotated[str | None, Header()] = None) -> dict:
    try:
        return verify_access_token(authorization)
    except jwt.PyJWTError:
        raise HTTPException(status_code=401, headers={"WWW-Authenticate": "Bearer"})


app = FastAPI()


@app.get("/api/me")
def me(claims: Annotated[dict, Depends(current_claims)]):
    return {"sub": claims["sub"], "roles": claims.get(ROLES_CLAIM, [])}
```
{% endtab %}

{% tab title="Node.js" %}
**Step 1: Install dependencies**

```bash
npm install jsonwebtoken@9 jwks-rsa@4 express@5
```

**Step 2: Verify the access token**

Create `authgear-auth.js` (ES module). The JWKS client is created once, from the `jwks_uri` in the OpenID Connect configuration, and caches the keys. `requireAuth` is an Express middleware that responds with HTTP 401 if the token is invalid.

```javascript
import jwt from "jsonwebtoken";
import jwksRsa from "jwks-rsa";

const AUTHGEAR_ENDPOINT = process.env.AUTHGEAR_ENDPOINT.replace(/\/$/, ""); // e.g. https://myapp.authgear.cloud
// The endpoint, or your API resource URI if the frontend requests a `resource`.
const AUTHGEAR_AUDIENCE = process.env.AUTHGEAR_AUDIENCE ?? AUTHGEAR_ENDPOINT;
export const ROLES_CLAIM = "https://authgear.com/claims/user/roles";

let jwksClientPromise;
function getJwksClient() {
  jwksClientPromise ??= fetch(`${AUTHGEAR_ENDPOINT}/.well-known/openid-configuration`)
    .then((res) => {
      if (!res.ok) throw new Error(`OIDC discovery failed: ${res.status}`);
      return res.json();
    })
    .then(({ jwks_uri }) =>
      // Caches keys by kid; an unknown kid triggers a (rate-limited) refetch.
      jwksRsa({ jwksUri: jwks_uri, cache: true, rateLimit: true, jwksRequestsPerMinute: 10 }),
    )
    .catch((err) => {
      jwksClientPromise = undefined; // retry discovery on the next request
      throw err;
    });
  return jwksClientPromise;
}

export async function verifyAccessToken(authorization) {
  if (!authorization?.startsWith("Bearer ")) throw new Error("missing bearer token");
  const token = authorization.slice("Bearer ".length);
  if (!token || token.includes(" ")) throw new Error("malformed bearer token");

  const client = await getJwksClient();
  const getKey = (header, callback) => {
    client.getSigningKey(header.kid).then(
      (key) => callback(null, key.getPublicKey()),
      (err) => callback(err),
    );
  };
  return new Promise((resolve, reject) => {
    jwt.verify(
      token,
      getKey,
      { algorithms: ["RS256"], issuer: AUTHGEAR_ENDPOINT, audience: AUTHGEAR_AUDIENCE },
      (err, claims) => (err ? reject(err) : resolve(claims)),
    );
  });
}

// Express middleware: sets req.auth to the token claims, or responds 401.
export async function requireAuth(req, res, next) {
  try {
    req.auth = await verifyAccessToken(req.get("Authorization"));
  } catch {
    res.set("WWW-Authenticate", "Bearer").sendStatus(401);
    return;
  }
  next();
}
```

**Step 3: Protect a route**

```javascript
import express from "express";
import { requireAuth, ROLES_CLAIM } from "./authgear-auth.js";

const app = express();

app.get("/api/me", requireAuth, (req, res) => {
  res.json({ sub: req.auth.sub, roles: req.auth[ROLES_CLAIM] ?? [] });
});

app.listen(process.env.PORT ?? 3001);
```
{% endtab %}

{% tab title="Go" %}
**Step 1: Install packages**

```bash
go get github.com/lestrrat-go/jwx/v3 github.com/lestrrat-go/httprc/v3
```

**Step 2: Verify the access token**

Create `authgear.go`. `jwk.Cache` keeps the keys and refreshes them in the background. It does not refetch when a token has an unknown `kid`, so `Verify` refreshes it once (at most every 30 seconds) when that happens, for example after a key rotation.

```go
package main

import (
	"context"
	"encoding/json"
	"errors"
	"fmt"
	"net/http"
	"strings"
	"sync"
	"time"

	"github.com/lestrrat-go/httprc/v3"
	"github.com/lestrrat-go/jwx/v3/jwk"
	"github.com/lestrrat-go/jwx/v3/jws"
	"github.com/lestrrat-go/jwx/v3/jwt"
)

const RolesClaim = "https://authgear.com/claims/user/roles"

type claimsKey struct{}

type Verifier struct {
	issuer   string
	audience string
	cache    *jwk.Cache
	jwksURI  string
	keys     jwk.Set

	mu          sync.Mutex
	lastRefresh time.Time
}

// NewVerifier discovers the JWKS URI and starts a background-refreshing key cache.
// audience is the endpoint, or your API resource URI if the frontend requests a `resource`.
func NewVerifier(ctx context.Context, endpoint, audience string) (*Verifier, error) {
	endpoint = strings.TrimSuffix(endpoint, "/")
	req, err := http.NewRequestWithContext(ctx, http.MethodGet, endpoint+"/.well-known/openid-configuration", nil)
	if err != nil {
		return nil, err
	}
	resp, err := http.DefaultClient.Do(req)
	if err != nil {
		return nil, err
	}
	defer resp.Body.Close()
	if resp.StatusCode != http.StatusOK {
		return nil, fmt.Errorf("OIDC discovery: unexpected status %d", resp.StatusCode)
	}
	var doc struct {
		JWKSURI string `json:"jwks_uri"`
	}
	if err := json.NewDecoder(resp.Body).Decode(&doc); err != nil {
		return nil, err
	}

	cache, err := jwk.NewCache(ctx, httprc.NewClient())
	if err != nil {
		return nil, err
	}
	if err := cache.Register(ctx, doc.JWKSURI); err != nil {
		return nil, err
	}
	keys, err := cache.CachedSet(doc.JWKSURI)
	if err != nil {
		return nil, err
	}
	return &Verifier{issuer: endpoint, audience: audience, cache: cache, jwksURI: doc.JWKSURI, keys: keys}, nil
}

func (v *Verifier) Verify(authorization string) (jwt.Token, error) {
	token, ok := strings.CutPrefix(authorization, "Bearer ")
	if !ok || token == "" || strings.Contains(token, " ") {
		return nil, errors.New("missing or malformed bearer token")
	}
	parsed, err := v.parse(token)
	if err != nil && v.refreshIfUnknownKID(token) {
		parsed, err = v.parse(token)
	}
	return parsed, err
}

func (v *Verifier) parse(token string) (jwt.Token, error) {
	// WithKeySet matches the token's kid and uses the key's alg (RS256).
	return jwt.ParseString(token,
		jwt.WithKeySet(v.keys),
		jwt.WithIssuer(v.issuer),
		jwt.WithAudience(v.audience),
		jwt.WithValidate(true),
	)
}

// refreshIfUnknownKID refetches the JWKS (at most every 30 s) when the token's kid
// is not cached, so a rotated key works without waiting for the periodic refresh.
func (v *Verifier) refreshIfUnknownKID(token string) bool {
	msg, err := jws.ParseString(token)
	if err != nil || len(msg.Signatures()) != 1 {
		return false
	}
	kid, ok := msg.Signatures()[0].ProtectedHeaders().KeyID()
	if !ok {
		return false
	}
	if _, found := v.keys.LookupKeyID(kid); found {
		return false
	}
	v.mu.Lock()
	defer v.mu.Unlock()
	if time.Since(v.lastRefresh) < 30*time.Second {
		return false
	}
	v.lastRefresh = time.Now()
	_, err = v.cache.Refresh(context.Background(), v.jwksURI)
	return err == nil
}

// Middleware responds 401 unless the request carries a valid access token.
func (v *Verifier) Middleware(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		token, err := v.Verify(r.Header.Get("Authorization"))
		if err != nil {
			w.Header().Set("WWW-Authenticate", "Bearer")
			http.Error(w, "unauthorized", http.StatusUnauthorized)
			return
		}
		next.ServeHTTP(w, r.WithContext(context.WithValue(r.Context(), claimsKey{}, token)))
	})
}

func TokenFromContext(ctx context.Context) (jwt.Token, bool) {
	token, ok := ctx.Value(claimsKey{}).(jwt.Token)
	return token, ok
}

// Roles returns the user's effective role keys; empty when the user has none.
func Roles(token jwt.Token) []string {
	var raw []any // JSON arrays decode to []any; Get into []string fails
	_ = token.Get(RolesClaim, &raw)
	roles := make([]string, 0, len(raw))
	for _, r := range raw {
		if s, ok := r.(string); ok {
			roles = append(roles, s)
		}
	}
	return roles
}
```

**Step 3: Protect a route**

Create `main.go`:

```go
package main

import (
	"context"
	"encoding/json"
	"log"
	"net/http"
	"os"
)

func main() {
	endpoint := os.Getenv("AUTHGEAR_ENDPOINT")
	audience := os.Getenv("AUTHGEAR_AUDIENCE")
	if audience == "" {
		audience = endpoint
	}
	verifier, err := NewVerifier(context.Background(), endpoint, audience)
	if err != nil {
		log.Fatal(err)
	}

	mux := http.NewServeMux()
	mux.Handle("GET /api/me", verifier.Middleware(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		token, _ := TokenFromContext(r.Context())
		sub, _ := token.Subject()
		w.Header().Set("Content-Type", "application/json")
		_ = json.NewEncoder(w).Encode(map[string]any{"sub": sub, "roles": Roles(token)})
	})))
	log.Fatal(http.ListenAndServe(":"+os.Getenv("PORT"), mux))
}
```
{% endtab %}

{% tab title="Java" %}
The following example uses Spring Boot 4 as an OAuth 2.0 resource server. Spring Security reads your OpenID Connect configuration, caches the JWKS, and checks the signature, `iss`, `aud` and `exp`.

**Step 1: Install dependencies**

Create a project on [Spring Initializr](https://start.spring.io/) with the **Spring Web** and **OAuth2 Resource Server** dependencies, or add them to your `pom.xml`:

```xml
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-security-oauth2-resource-server</artifactId>
</dependency>
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-webmvc</artifactId>
</dependency>
```

**Step 2: Configure the resource server**

Add the following to `src/main/resources/application.properties`:

```properties
# Your Authgear endpoint, e.g. https://myapp.authgear.cloud (no trailing slash). Spring reads
# <issuer-uri>/.well-known/openid-configuration, checks iss, and fetches the JWKS from it.
spring.security.oauth2.resourceserver.jwt.issuer-uri=${AUTHGEAR_ENDPOINT}
# The endpoint, or your API resource URI if the frontend requests a `resource`.
spring.security.oauth2.resourceserver.jwt.audiences=${AUTHGEAR_AUDIENCE:${AUTHGEAR_ENDPOINT}}
# Map Authgear roles to authorities: role "admin" -> ROLE_admin -> hasRole("admin").
spring.security.oauth2.resourceserver.jwt.authorities-claim-name=https://authgear.com/claims/user/roles
spring.security.oauth2.resourceserver.jwt.authority-prefix=ROLE_
```

**Step 3: Configure Spring Security**

Create `SecurityConfig.java`. The `JwtTypeValidator` bean is required: Authgear access tokens have the JOSE header `"typ": "at+jwt"`, and Spring Security 7 accepts only `"typ": "JWT"` by default, so it rejects every Authgear access token with HTTP 401.

```java
package com.example.api;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.config.Customizer;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.http.SessionCreationPolicy;
import org.springframework.security.oauth2.jwt.JwtTypeValidator;
import org.springframework.security.web.SecurityFilterChain;

@Configuration
public class SecurityConfig {
    @Bean
    SecurityFilterChain api(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/api/admin/**").hasRole("admin")
                .anyRequest().authenticated())
            .oauth2ResourceServer(oauth2 -> oauth2.jwt(Customizer.withDefaults()))
            .sessionManagement(session -> session.sessionCreationPolicy(SessionCreationPolicy.STATELESS));
        return http.build();
    }

    // Authgear access tokens have "typ": "at+jwt". Spring Security 7 accepts only "JWT"
    // unless a JwtTypeValidator bean replaces its default.
    @Bean
    JwtTypeValidator authgearAccessTokenType() {
        return new JwtTypeValidator("at+jwt");
    }
}
```

{% hint style="info" %}
**Spring Boot 3.5 (Spring Security 6.5):** the starters are `spring-boot-starter-oauth2-resource-server` and `spring-boot-starter-web`. Keep the same properties and the `JwtTypeValidator` bean, and also turn off the type check of the underlying Nimbus library. Otherwise every token fails with `JOSE header typ (type) at+jwt not allowed`. Add this bean to `SecurityConfig`:

```java
import org.springframework.boot.autoconfigure.security.oauth2.resource.servlet.JwkSetUriJwtDecoderBuilderCustomizer;

@Bean
JwkSetUriJwtDecoderBuilderCustomizer authgearSkipNimbusTypeCheck() {
    return builder -> builder.validateType(false);
}
```
{% endhint %}

**Step 4: Read the user in a controller**

```java
package com.example.api;

import java.util.List;
import java.util.Map;
import java.util.Objects;

import org.springframework.security.core.annotation.AuthenticationPrincipal;
import org.springframework.security.oauth2.jwt.Jwt;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class MeController {
    static final String ROLES_CLAIM = "https://authgear.com/claims/user/roles";

    @GetMapping("/api/me")
    Map<String, Object> me(@AuthenticationPrincipal Jwt jwt) {
        List<String> roles = Objects.requireNonNullElse(jwt.getClaimAsStringList(ROLES_CLAIM), List.of());
        return Map.of("sub", jwt.getSubject(), "roles", roles);
    }

    @GetMapping("/api/admin/ping")
    Map<String, String> adminPing() {
        return Map.of("status", "ok");
    }
}
```
{% endtab %}

{% tab title="PHP" %}
**Step 1: Install packages**

```bash
composer require firebase/php-jwt:^7 guzzlehttp/guzzle:^7 symfony/cache
```

**Step 2: Verify the access token**

Create `authgear_auth.php`. php-jwt checks the signature, `exp`, `nbf` and `iat`; the function checks `iss` and `aud` itself. PHP keeps no state between requests, so the keys are kept in a PSR-6 cache.

```php
<?php
require __DIR__ . '/vendor/autoload.php';

use Firebase\JWT\CachedKeySet;
use Firebase\JWT\JWT;
use GuzzleHttp\Client;
use GuzzleHttp\Psr7\HttpFactory;
use Symfony\Component\Cache\Adapter\FilesystemAdapter;

const ROLES_CLAIM = 'https://authgear.com/claims/user/roles';

/** Returns the claims of a valid Authgear access token, or throws. */
function verify_access_token(?string $authorization): stdClass
{
    $endpoint = rtrim(getenv('AUTHGEAR_ENDPOINT'), '/'); // e.g. https://myapp.authgear.cloud
    // The endpoint, or your API resource URI if the frontend requests a `resource`.
    $audience = getenv('AUTHGEAR_AUDIENCE') ?: $endpoint;

    if ($authorization === null || !str_starts_with($authorization, 'Bearer ')) {
        throw new UnexpectedValueException('missing bearer token');
    }
    $token = substr($authorization, strlen('Bearer '));
    if ($token === '' || str_contains($token, ' ')) {
        throw new UnexpectedValueException('malformed bearer token');
    }

    // jwks_uri from <endpoint>/.well-known/openid-configuration; fixed for every Authgear project.
    // Keys are cached across requests; an unknown kid triggers a rate-limited refetch.
    $keys = new CachedKeySet(
        $endpoint . '/oauth2/jwks',
        new Client(['timeout' => 5]),
        new HttpFactory(),
        new FilesystemAdapter('authgear-jwks'),
        3600,  // cache keys for 1 hour
        true,  // rate-limit refetches
        'RS256',
    );
    // Verifies the RS256 signature, exp, nbf and iat.
    $claims = JWT::decode($token, $keys);

    if (($claims->iss ?? null) !== $endpoint) {
        throw new UnexpectedValueException('wrong issuer');
    }
    if (!in_array($audience, (array) ($claims->aud ?? []), true)) {
        throw new UnexpectedValueException('wrong audience');
    }
    return $claims;
}
```

**Step 3: Protect a route**

```php
<?php
require __DIR__ . '/authgear_auth.php';

header('Content-Type: application/json');
try {
    $claims = verify_access_token($_SERVER['HTTP_AUTHORIZATION'] ?? null);
} catch (Throwable $e) {
    http_response_code(401);
    header('WWW-Authenticate: Bearer');
    echo json_encode(['error' => 'unauthorized']);
    exit;
}
echo json_encode(['sub' => $claims->sub, 'roles' => $claims->{ROLES_CLAIM} ?? []]);
```

In Laravel, call `verify_access_token($request->header('Authorization'))` from a middleware and `abort(401)` if it throws.
{% endtab %}

{% tab title="ASP.NET" %}
**Step 1: Install NuGet packages**

```bash
dotnet add package Microsoft.AspNetCore.Authentication.JwtBearer --version 10.0.16
dotnet add package Microsoft.Bcl.Cryptography --version 10.0.16
```

These versions are for .NET 10. JwtBearer depends on `Microsoft.Bcl.Cryptography` 10.0.2, which has a known vulnerability (`NU1903`), so add the patched version explicitly.

**Step 2: Configure JWT authentication and protect a route**

The following `Program.cs` uses the Minimal API model. JwtBearer reads `{Authority}/.well-known/openid-configuration`, caches the JWKS, and checks the signature, `iss`, `aud` and `exp`.

```csharp
using Microsoft.AspNetCore.Authentication.JwtBearer;

const string RolesClaim = "https://authgear.com/claims/user/roles";

var builder = WebApplication.CreateBuilder(args);

// e.g. https://myapp.authgear.cloud (no trailing slash)
var endpoint = builder.Configuration["AUTHGEAR_ENDPOINT"]
    ?? throw new InvalidOperationException("AUTHGEAR_ENDPOINT is not set");
// The endpoint, or your API resource URI if the frontend requests a `resource`.
var audience = builder.Configuration["AUTHGEAR_AUDIENCE"] ?? endpoint;

builder.Services
    .AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options =>
    {
        // Reads {Authority}/.well-known/openid-configuration and caches the JWKS (refetched on unknown kid).
        options.Authority = endpoint;
        options.Audience = audience;
        options.RequireHttpsMetadata = !builder.Environment.IsDevelopment();
        options.MapInboundClaims = false; // keep "sub" and the roles claim names as issued
        options.TokenValidationParameters.ValidIssuer = endpoint;
        options.TokenValidationParameters.ValidAlgorithms = ["RS256"];
        options.TokenValidationParameters.NameClaimType = "sub";
        options.TokenValidationParameters.RoleClaimType = RolesClaim;
    });
builder.Services.AddAuthorization();

var app = builder.Build();
// Authentication must come before authorization.
app.UseAuthentication();
app.UseAuthorization();

app.MapGet("/api/me", (HttpContext context) => new
{
    sub = context.User.FindFirst("sub")?.Value,
    roles = context.User.FindAll(RolesClaim).Select(c => c.Value).ToArray(),
}).RequireAuthorization();

app.MapGet("/api/admin/ping", () => new { status = "ok" })
    .RequireAuthorization(policy => policy.RequireRole("admin"));

app.Run();
```

For controller-based APIs, add `[Authorize]` or `[Authorize(Roles = "admin")]` to your controller class or action methods.
{% endtab %}
{% endtabs %}

### Test with an access token

Get an access token from your frontend after the user logs in, for example with the Web SDK:

```javascript
await authgear.refreshAccessTokenIfNeeded();
console.log(authgear.accessToken);
```

Then call your API with it:

```bash
curl -i http://localhost:3001/api/me -H "Authorization: Bearer <ACCESS_TOKEN>"
```

If every token is rejected, decode one at [jwt.io](https://jwt.io) and compare its `iss` and `aud` with `AUTHGEAR_ENDPOINT` and `AUTHGEAR_AUDIENCE`. A token that is not three dot-separated parts is an opaque token: turn on **Issue JWT as access token** and log in again.

### Check the validity of JWT

The `auth_time` claim in an **OIDC ID token** represents the time **when the user authentication occurred**. Extract the `auth_time` claim from the token, which should represent the time of the original authentication in seconds. If the difference between the current time and `auth_time` exceeds your threshold (for example, 5 minutes), initiate the [re-authentication](../../authentication-and-access/authentication/reauthentication.md) process.

See an example of how to verify the signature of the ID token, and then validate the claims `auth_time` inside [here](../../authentication-and-access/authentication/reauthentication.md#backend-integration).

## Decode user from cookies

Validating JWT in your application server is _currently_ only available for **Token-based authentication**.

{% hint style="info" %}
For Cookie-based authentication, JWT in cookies is not supported yet. [You can track the issue here](https://github.com/authgear/authgear-server/issues/1180).
{% endhint %}
