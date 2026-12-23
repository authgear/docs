---
description: >-
  Add an OkHttp interceptor to your Android app that refreshes the Authgear
  access token and adds it to the header of your API requests.
---

# Android OkHttp Interceptor

If your app calls its API with [OkHttp](https://square.github.io/okhttp/), an interceptor can refresh the access token and add it to every request for you. The Authgear Android SDK on Maven Central doesn't include one, so add this class to your app.

## Add the interceptor

{% tabs %}
{% tab title="Kotlin" %}
```kotlin
import com.oursky.authgear.Authgear
import okhttp3.Interceptor
import okhttp3.Response
import java.io.IOException

class AuthgearInterceptor(private val authgear: Authgear) : Interceptor {
    override fun intercept(chain: Interceptor.Chain): Response {
        val accessToken = try {
            // Refreshes only when the access token has expired.
            authgear.refreshAccessTokenIfNeededSync()
        } catch (e: IOException) {
            throw e
        } catch (e: Exception) {
            // OkHttp expects IOException; anything else crashes an async call.
            throw IOException("Failed to refresh the access token", e)
        }
        val request = chain.request().newBuilder().apply {
            if (accessToken != null) {
                header("Authorization", "Bearer $accessToken")
            }
        }.build()
        return chain.proceed(request)
    }
}
```
{% endtab %}

{% tab title="Java" %}
```java
import com.oursky.authgear.Authgear;
import java.io.IOException;
import okhttp3.Interceptor;
import okhttp3.Request;
import okhttp3.Response;

public class AuthgearInterceptor implements Interceptor {
    private final Authgear authgear;

    public AuthgearInterceptor(Authgear authgear) {
        this.authgear = authgear;
    }

    @Override
    public Response intercept(Chain chain) throws IOException {
        String accessToken;
        try {
            // Refreshes only when the access token has expired.
            accessToken = authgear.refreshAccessTokenIfNeededSync();
        } catch (RuntimeException e) {
            // OkHttp expects IOException; anything else crashes an async call.
            throw new IOException("Failed to refresh the access token", e);
        }
        Request.Builder builder = chain.request().newBuilder();
        if (accessToken != null) {
            builder.header("Authorization", "Bearer " + accessToken);
        }
        return chain.proceed(builder.build());
    }
}
```
{% endtab %}
{% endtabs %}

## Use it

Add the interceptor when you build your `OkHttpClient`:

{% tabs %}
{% tab title="Kotlin" %}
```kotlin
val client = OkHttpClient.Builder()
    .addInterceptor(AuthgearInterceptor(authgear))
    .build()
```
{% endtab %}

{% tab title="Java" %}
```java
OkHttpClient client = new OkHttpClient.Builder()
    .addInterceptor(new AuthgearInterceptor(authgear))
    .build();
```
{% endtab %}
{% endtabs %}

Every request the client sends now carries the user's access token. A request sent while the user is logged out goes without an `Authorization` header, and your API responds with `401`.

`refreshAccessTokenIfNeededSync()` blocks while it refreshes. OkHttp runs interceptors on the thread that sends the request, so send requests with `enqueue()`, or call `execute()` from a background thread, never from the main thread.
