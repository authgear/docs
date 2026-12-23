---
description: Authentication for Spring Boot App with Authgear and OAuth2
---

# Java Spring Boot

In this guide, you will learn how to add authentication to your Java Spring Boot application using [OAuth2](https://tools.ietf.org/html/rfc6749) with Authgear as the **Identity Provider (IdP)**.

### Learning objectives

You will learn the following:

* How to create an app on Authgear.
* How to enable Email based login.
* Add sign-up and login features to Spring Boot App.

### **Prerequisites**

Before you get started, you will need the following:

* Java 17 or higher.
* A **free Authgear account**. [Sign up](https://accounts.portal.authgear.com/signup) if you don't have one already.

### Add login to your Spring Webapp

### Part 1: Configure Authgear

To use Authgear services, you’ll need an application set up in the [Authgear Portal](https://portal.authgear.com/). The Authgear application is where you will configure how you want authentication to work for the project you are developing.

#### Step 1: Configure an application

Log in to the [Authgear Portal](https://portal.authgear.com/) and select your project. Go to **Applications** > **Client Applications** in the sidebar, then click **Add Application**.

<figure><img src="../../.gitbook/assets/portal-client-applications.jpg" alt="Client Applications page in the Authgear Portal"><figcaption><p>Client Applications</p></figcaption></figure>

On the **New Application** page, enter a **Name** (for example, "My App") and select the **Java (Spring Boot)** card under **Website**. Under **How does your backend authenticate users with Authgear?**, keep **OIDC tokens (recommended)** selected. Then click **Create application**.

<figure><img src="../../.gitbook/assets/portal-new-app-spring-boot.jpg" alt="New Application page with the Java (Spring Boot) card selected"><figcaption><p>Select Java (Spring Boot)</p></figcaption></figure>

Every application in Authgear has a unique client ID that the Spring Boot [OAuth 2 Client](https://docs.spring.io/spring-security/reference/reactive/oauth2/client/index.html) uses to call Authgear. The application opens on the **Quick Start** tab. Open the **Settings** tab and note down these values for the client app config:

* The issuer: the **Endpoint** in the **Basic Info** section (for example, `https://example-auth.authgear.cloud`)
* The **Client ID**, in the **Basic Info** section
* The **Client Secret**, in the **Client Secrets** section. Click **Reveal** if it is hidden.
* The OpenID endpoints, in the **Endpoints** section

#### Step 2: Configure **Redirect URI**

A **Redirect URI** is a URL in your application that you would like Authgear to redirect users to after they have authenticated. In our case, it will be a home page for our Spring Boot App. If not set, users will not be returned to your application after they log in.

To follow the example in this post, go to the **URIs** section of the **Settings** tab. Under **Authorized Redirect URIs**, replace the default `http://localhost/after-authentication` with the following URL. Then click **Save**.

```
http://localhost:8080/login/oauth2/code/authgear
```

Under **Post Logout Redirect URIs**, add the page Authgear should send users back to after they log out:

```
http://localhost:8080/
```

<figure><img src="../../.gitbook/assets/portal-settings-uris-web.jpg" alt="URIs section of the application settings"><figcaption><p>Authorized Redirect URIs</p></figcaption></figure>

#### Step 3: Choose a Login method

After you create the Authgear app, you choose how users need to **authenticate on the login page**. In the Portal sidebar, go to **Authentication** > **Login Methods**. You can choose a login method such as email, mobile, social login, username, or a custom method. For this demo, select **Email** and then **Passwordless**. Users register and log in with their email address. They receive a one-time password (OTP) by email and enter the code to use the app.

<figure><img src="../../.gitbook/assets/image (36).png" alt="Login Methods page with Email and Passwordless selected"><figcaption></figcaption></figure>

### Part 2: Configure Spring Boot application

#### Step 1: Add Spring dependencies

To create a new Spring Boot 4 application you use the [Spring Initializr](https://start.spring.io/). Then you add dependencies to pom.xml file such as [spring-boot-starter-security-oauth2-client](https://mvnrepository.com/artifact/org.springframework.boot/spring-boot-starter-security-oauth2-client). This starter provides all the Spring Security dependencies needed to add authentication to your web application and Thymeleaf is used just to build a single page UI.

```xml
  <dependencies>
      <dependency>
          <groupId>org.springframework.boot</groupId>
          <artifactId>spring-boot-starter-webmvc</artifactId>
      </dependency>
      <dependency>
          <groupId>org.springframework.boot</groupId>
          <artifactId>spring-boot-starter-security-oauth2-client</artifactId>
      </dependency>
      <dependency>
          <groupId>org.springframework.boot</groupId>
          <artifactId>spring-boot-starter-thymeleaf</artifactId>
      </dependency>
      <dependency>
          <groupId>org.thymeleaf.extras</groupId>
          <artifactId>thymeleaf-extras-springsecurity6</artifactId>
      </dependency>
  </dependencies>
```

#### Step 2: Configure OIDC authentication with Authgear

Spring Security makes it easy to configure your application for authentication with OIDC providers such as Authgear. Add your Authgear provider configuration to the **application.properties** file. The values from your Authgear app come from environment variables, so the client secret stays out of the file:

```properties
spring.security.oauth2.client.registration.authgear.client-id=${AUTHGEAR_CLIENT_ID}
spring.security.oauth2.client.registration.authgear.client-secret=${AUTHGEAR_CLIENT_SECRET}
spring.security.oauth2.client.registration.authgear.authorization-grant-type=authorization_code
spring.security.oauth2.client.registration.authgear.scope=openid,offline_access
spring.security.oauth2.client.registration.authgear.redirect-uri={baseUrl}/login/oauth2/code/{registrationId}
# Spring reads the other endpoints from the issuer's discovery document.
spring.security.oauth2.client.provider.authgear.issuer-uri=${AUTHGEAR_ENDPOINT}
```

Spring reads the other endpoints, such as the token and JWKS endpoints, from the OpenID Connect discovery document of the issuer. `AUTHGEAR_ENDPOINT` must match the issuer of your Authgear project exactly, so do not add a trailing slash. Spring fills in `{baseUrl}` and `{registrationId}`, so the redirect URI is `http://localhost:8080/login/oauth2/code/authgear` when you run the app locally. It must match the URI you registered in Step 2 exactly; a trailing slash makes it a different URI.

#### Step 3: Add login to your application

To enable user login with Authgear, create a configuration class with the `@EnableMethodSecurity` annotation and a **SecurityFilterChain** bean:

```java
package com.authgear.example.security;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.config.annotation.method.configuration.EnableMethodSecurity;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.oauth2.client.oidc.web.logout.OidcClientInitiatedLogoutSuccessHandler;
import org.springframework.security.oauth2.client.registration.ClientRegistrationRepository;
import org.springframework.security.web.SecurityFilterChain;

import static org.springframework.security.config.Customizer.withDefaults;

@Configuration
@EnableMethodSecurity(securedEnabled = true)
public class SecurityConfig {

    @Bean
    public SecurityFilterChain configure(HttpSecurity http, ClientRegistrationRepository clientRegistrations) throws Exception {
        // Redirects to Authgear's end_session_endpoint with id_token_hint, then back to the home page.
        var logoutSuccessHandler = new OidcClientInitiatedLogoutSuccessHandler(clientRegistrations);
        logoutSuccessHandler.setPostLogoutRedirectUri("{baseUrl}/");

        http.authorizeHttpRequests((requests) -> requests
                // allow anonymous access to the root page
                .requestMatchers("/").permitAll()
                // authenticate all other requests
                .anyRequest().authenticated())
            // enable OAuth2/OIDC
            .oauth2Login(withDefaults())
            // end the Authgear session on logout too
            .logout(logout -> logout.logoutSuccessHandler(logoutSuccessHandler));
        return http.build();
    }
}
```

By default, Spring Security logs the user out on a `POST` request to `/logout`. It then ends the Spring session, and `OidcClientInitiatedLogoutSuccessHandler` redirects to Authgear's end session endpoint, which it reads from the discovery document. It sends `id_token_hint`, so Authgear knows which session to end and logs the user out without asking, and `post_logout_redirect_uri` (`http://localhost:8080/` when you run locally), which must be one of the **Post Logout Redirect URIs** you added in Step 2.

#### Step 4: Add the front page

We create a simple home.html page using Thymeleaf templates. When a user opens the page running on http://localhost:8080/, we show the page with buttons for login or logout. Create `src/main/resources/templates/home.html`:

```html
<html xmlns:th="http://www.thymeleaf.org"
      xmlns:sec="http://www.thymeleaf.org/extras/spring-security">
<head>
    <title>Home</title>
    <meta charset="utf-8"/>
    <meta http-equiv="X-UA-Compatible" content="IE=edge"/>
    <meta name="viewport" content="width=device-width, initial-scale=1"/>

    <script src="https://cdn.tailwindcss.com"></script>
</head>
<body id="samples">

<div class="relative flex min-h-screen flex-col justify-center overflow-hidden bg-gray-50 py-2">
    <div class="relative bg-white p-8 shadow-xl ring-1 ring-gray-900/5 sm:mx-auto sm:rounded-lg">
        <div class="mx-auto">
            <div class="divide-y divide-gray-300/50">
                <div class="space-y-6 py-8 text-base leading-7 text-gray-600">
                    <h2 class="text-3xl font-bold">Authentication for Spring Boot App with Authgear and OAuth2</h2>
                    <div th:unless="${#authorization.expression('isAuthenticated()')}">
                        <p>Congratulations!</p>
                        <p>You have just successfully configured and started this example.</p>
                        <p>This example shows you how to use the <a href="https://www.authgear.com/"
                                                                    class="text-blue-500">Authgear</a> to add the Authorization Code Flow to your application.</p>
                        <p>When you click the login button below, you will be redirected to the login page on your Authgear
                            app. After you authenticate, you will be returned to this application.</p>
                    </div>

                    <div th:if="${#authorization.expression('isAuthenticated()')}">
                        <!-- Not every user has an email; sub is always set. -->
                        <p>Welcome home, <span
                                th:text="${#authentication.principal.email ?: #authentication.principal.subject}">Back</span>!</p>
                        <p>You have successfully authenticated against Authgear, and have been redirected back to the login page.</p>
                    </div>
                </div>
                <div class="pt-8 text-base font-semibold leading-7">
                    <form method="get" th:action="@{/oauth2/authorization/authgear}"
                          th:unless="${#authorization.expression('isAuthenticated()')}">
                        <button class="bg-blue-500 hover:bg-blue-700 text-white font-bold py-2 px-4 rounded-full leading-6"
                                type="submit">Login
                        </button>
                    </form>
                    <form method="post" th:action="@{/logout}" sec:authorize="isAuthenticated()"
                          class="d-flex" style="margin-block-end: inherit">
                        <input type="hidden" th:name="${_csrf.parameterName}" th:value="${_csrf.token}"/>
                        <button class="bg-red-500 hover:bg-red-700 text-white font-bold py-2 px-4 rounded-full leading-6"
                                type="submit">Logout
                        </button>
                    </form>
                </div>
            </div>
        </div>
    </div>
</div>
</body>
</html>
```

The login button sends the user to `/oauth2/authorization/authgear`, where Spring starts the login with Authgear. The logout form posts to `/logout` with the CSRF token. A signed-in user is greeted by email, or by their user ID (`sub`) if they have no email.

The page looks like this:

<figure><img src="https://uploads-ssl.webflow.com/60658b47b03f0c77e8c14884/64ae4b0a99ffe304fc9e50f4_Untitled%20(11).png" alt=""><figcaption></figcaption></figure>

#### Step 5: Add controller

Next, we create a controller class to handle the incoming request. This controller renders the home.html page. When the user authenticates, the application retrieves the user's profile information attributes to render the page.

```java
@Controller
public class HomeController {
    @GetMapping("/")
    String home() {
        return "home";
    }
}
```

#### Step 6: Run the Application

Set the values from your Authgear app as environment variables, then run the application with the Maven wrapper:

```sh
export AUTHGEAR_ENDPOINT=https://myapp.authgear.cloud  # no trailing slash
export AUTHGEAR_CLIENT_ID=<client id>
export AUTHGEAR_CLIENT_SECRET=<client secret>
./mvnw spring-boot:run
```

You can also run the main ExampleApplication.java file from your editor, with the same environment variables. The sample application will be available at http://localhost:8080/.

<figure><img src="https://uploads-ssl.webflow.com/60658b47b03f0c77e8c14884/64ae61c4c93bc48ef731785f_Untitled%20(13).png" alt=""><figcaption></figcaption></figure>

Click on the **Login** button to be redirected to the Authgear login page.

<figure><img src="https://uploads-ssl.webflow.com/60658b47b03f0c77e8c14884/64ae61ca49cc298d411f03d6_Untitled%20(14).png" alt=""><figcaption></figcaption></figure>

You can also customize the login page UI view from the Authgear Portal. After you sign up, you will receive an OTP code in your email to verify your identity.

<figure><img src="https://uploads-ssl.webflow.com/60658b47b03f0c77e8c14884/64ae61e40046a0f0dbeff9d0_Untitled%20(15).png" alt=""><figcaption></figcaption></figure>

And log into your new account, you will be redirected back to the home page:

<figure><img src="https://uploads-ssl.webflow.com/60658b47b03f0c77e8c14884/64ae61eb29d7e0cb537f5f01_Untitled%20(16).png" alt=""><figcaption></figcaption></figure>

You have successfully configured a Spring Boot application to use Authgear for authentication. Now users can sign up for a new account, log in, and log out. The full source code of the example can be found [on GitHub](https://github.com/authgear/authgear-example-spring).

### Next steps

There is so much more you can do with Authgear. Explore other means of login methods such as using [Magic links](../../authentication-and-access/authentication/add-email-magic-link-login.md) in an email, [social logins](../../authentication-and-access/social-enterprise-login-providers/README.md), or [WhatsApp OTP](../../authentication-and-access/authentication/whatsapp-otp-login.md). For the current application, you can also [add more users](../../concepts/user-identity-and-authenticator.md) from the Authgear portal.
