---
description: >-
  User profiles in Authgear combine OIDC standard attributes and your own custom
  attributes. Learn what each attribute holds and who can see or edit it.
---

# What is User Profile

A user profile holds information about an end-user, such as their name, email address, address and unique identifier. You manage profiles in the Portal and through the Admin API. End-users manage their own profile in the Profile section of the [User Settings page](../../customization/ui-customization/built-in-ui/user-settings.md).

A profile has two kinds of attributes. Authgear defines the standard attributes, which are common profile fields. You define custom attributes for the needs of your project.

## Standard Attributes

Authgear supports the following [**Standard Claims** defined by the OIDC specification](https://openid.net/specs/openid-connect-core-1_0.html#StandardClaims). Some of them are hidden by default. To change who can see or edit an attribute, choose its [access group](access-user-profiles.md#access-groups) in the Portal.

| Attribute name | Default Access Group | Format                                                                                |
| -------------- | -------------------- | ------------------------------------------------------------------------------------- |
| Name           | Hidden               | String                                                                                |
| Given Name     | Full Access          | String                                                                                |
| Family Name    | Full Access          | String                                                                                |
| Middle Name    | Hidden               | String                                                                                |
| Nickname       | Hidden               | String                                                                                |
| Profile        | Hidden               | URL String                                                                            |
| Picture        | Full Access          | URL String                                                                            |
| Website        | Hidden               | URL String                                                                            |
| Gender         | Full Access          | `male`, `female` or Custom String                                                     |
| Birthdate      | Full Access          | Date in YYYY-MM-DD                                                                    |
| Timezone       | Full Access          | [tz database zone name](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones) |
| Language       | Full Access          | BCP47 language tag enabled by the project                                             |
| Address        | Hidden               | JSON Object                                                                           |

### Validate standard attributes

You can set rules for the values that Name, Given Name, Family Name, Middle Name, Nickname and each part of Address accept. Go to **Portal** > **User Profile**, open the **Standard Attributes** tab and click **Manage validation**. For each attribute, you can set a minimum and maximum length, the allowed characters, and a pattern with an error message to show when a value doesn't match.

<figure><img src="../../.gitbook/assets/user-profile-validation.png" alt="Validation page for standard attributes"><figcaption></figcaption></figure>

Authgear checks the rules when a value is saved. Values saved before a rule changed aren't checked again.

### Standard Attributes that are coupled with Identities

The following attributes are coupled with the end-user's [identities](../../concepts/identity-fundamentals.md): the email addresses, phone numbers and usernames they sign in with. If the end-user signs in with a third-party identity provider, these attributes are coupled with the matching attributes the provider returns.

* `email`
* `email_verified`
* `phone_number`
* `phone_number_verified`
* `preferred_username`

These attributes are set when the user enters them during sign-up or verifies their email address or phone number. An admin can also set them in the Portal, under **User Management** > **Users** > a user > **Identities**, or through the Admin API.

The login methods enabled for the project decide which identities are available.

## Custom Attributes

You can add your own attributes to the user profile. UserInfo returns them as a JSON object under the `custom_attributes` key.

```json5
{
    ...,
    "custom_attributes": {
        "department": "example department"
    }
}
```

### Add new custom attributes

Go to **Portal** > **User Profile**, open the **Custom Attributes** tab and click **Add New Attribute**. A new custom attribute starts in the **Internal** access group.

The name can contain only lowercase letters (`a-z`), digits (`0-9`) and underscores (`_`). It must start with a lowercase letter and must not end with an underscore. The [User Settings page](../../customization/ui-customization/built-in-ui/user-settings.md) shows the name in title case, with underscores replaced by spaces: `my_string` is shown as `My String`.

Authgear supports the following attribute types:

* String
* Number
* Integer
* Dropdown
* Phone Number
* Email Address
* URL
* Country Code

### Modify custom attributes

In the **Custom Attributes** tab, click **Edit attributes** to change an attribute's name and its validation settings, such as the minimum and maximum value. You can't change an attribute's type after you create it. To move to a new type, create a new attribute, copy the values over, then rename the old attribute and move it to the **Hidden** access group.

### Delete custom attributes

You can't delete a custom attribute. To retire one, rename it and move it to the **Hidden** access group.

### Custom attribute order

To change the order of custom attributes, drag the handle next to an attribute in the **Custom Attributes** tab. The [User Settings page](../../customization/ui-customization/built-in-ui/user-settings.md) shows the attributes in this order.

## User Profile Configuration

In the Portal, you control who can see or edit each attribute by choosing its [access group](access-user-profiles.md#access-groups). Every attribute is always stored, but you can make it hidden or read-only for each role to suit your project.

These parties can access the user profile:

### The Admin API

Through [the Admin API](../../reference/apis/admin-api/), developers **always** have **full access** to **all** standard and custom attributes. They can view and edit every attribute.

### The Portal

Admins can view or edit attributes in the Authgear Portal. This is the **Portal** role in the access settings.

### The App

This is the **App** role in the access settings. It covers any session bearer: anyone with a valid session cookie or access token, such as the end-user, your mobile app or your website. A session bearer can read the attributes of the end-user the session belongs to from [the UserInfo endpoint](../../reference/apis/oauth-2.0-and-openid-connect-oidc/userinfo.md) and [the resolver endpoint](../../get-started/backend-api/nginx.md).

### The End-user

This is the **User Settings** role in the access settings. End-users can view or edit attributes in the Profile section of the [User Settings page](../../customization/ui-customization/built-in-ui/user-settings.md).

## Profiles from Third-party Identity Providers

Authgear supports many [social and enterprise identity providers](../../authentication-and-access/social-enterprise-login-providers/). When an end-user signs up through one, the provider returns a set of attributes about them, and Authgear copies those attributes into their profile.

[The specification](https://github.com/authgear/authgear-server/blob/master/docs/specs/user-profile/design.md#standard-attributes-population) describes how Authgear fills in the profile.
