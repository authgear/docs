---
description: Learn how to update a User profile's custom attributes on sign-up using Hooks
---

# Update user profile on sign-up using Hooks

With [Hooks](../../customization/events-hooks/denohooks.md), you can fill in a user's [custom attributes](profile-custom-attributes.md) when the user signs up. This is useful for [profile enrichment](https://www.authgear.com/post/how-profile-enrichment-can-boost-your-product/): adding details from outside sources to the data you already hold about a user.

Here is how to set it up.

**Step 1.** Log in to the [Authgear Portal](https://portal.authgear.com/). If you don't have an account, [sign up for free](https://accounts.portal.authgear.com/signup).

**Step 2.** Go to **User Profile** and open the **Custom Attributes** tab.

**Step 3.** Add three custom attributes: `city`, `country`, and `timezone`.

<figure><img src="../../.gitbook/assets/user-profile-hooks-custom-attributes.png" alt="The Custom Attributes tab with city, country and timezone"><figcaption></figcaption></figure>

**Step 4.** Go to **Advanced** > **Hooks**.

**Step 5.** On the **Blocking Events** tab, click **Add**.

**Step 6.** Under **Event**, select `user.pre_create`. Set **Type** to **TypeScript**, then click **Edit**.

<figure><img src="../../.gitbook/assets/user-profile-hooks-blocking-hook.png" alt="A blocking hook for user.pre_create with the TypeScript type"><figcaption></figcaption></figure>

**Step 7.** Write the hook. It can call any external API and return the values as custom attributes. This example looks up an IP address with the IP Geolocation API:

```typescript
import { EventUserPreCreate, EventUserPreCreateHookResponse } from "https://raw.githubusercontent.com/authgear/authgear_deno_hook/v3.1.0/mod.ts";

export default async function (e: EventUserPreCreate): Promise<EventUserPreCreateHookResponse> {
  // Your IP Geolocation API key
  const apiKey = "MY_API_KEY";
  // The IP address to look up
  const ipAddress = "8.8.8.8";

  // Fetch data from the IP Geolocation API
  const response = await fetch(`https://api.ipgeolocation.io/ipgeo?apiKey=${apiKey}&ip=${ipAddress}`);
  const data = await response.json();

  return {
    is_allowed: true,
    mutations: {
      user: {
        custom_attributes: {
          city: data.city,
          country: data.country_name,
          timezone: data.time_zone.name,
        },
      },
    },
  };
}
```

<figure><img src="../../.gitbook/assets/user-profile-hooks-edit-script.png" alt="The hook script in the Edit Script editor"><figcaption></figcaption></figure>

**Step 8.** Click **Finish Editing**, then **Save**.

**Step 9.** To test the hook, go to **User Management** > **Users** and click **Create User**.

<figure><img src="../../.gitbook/assets/user-profile-hooks-create-user.png" alt="The Create User screen"><figcaption></figcaption></figure>

**Step 10.** Open the new user's **Profile** tab. The hook has filled in the custom attributes:

<figure><img src="../../.gitbook/assets/user-profile-hooks-user-details.png" alt="The new user's custom attributes filled in by the hook"><figcaption></figcaption></figure>

#### Next steps

Next, learn the ways to [access user profiles](access-user-profiles.md).
