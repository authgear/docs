---
description: >-
  Learn how to add custom attributes to user profiles and manage existing custom
  attributes
---

# Profile Custom Attributes

A user's profile in Authgear has two types of attributes:

* **Standard attributes** are common profile fields that every project has, such as Primary Email, Primary Phone, Username, Name and Birthdate.
* **Custom attributes** are fields you add for your own project. For example, you can add a `post_code` attribute so users can enter their post code in their profile.

Authgear returns all custom attributes in the [UserInfo](../../reference/apis/oauth-2.0-and-openid-connect-oidc/userinfo.md) response, under the `custom_attributes` field.

This guide shows how to add a custom attribute and how to manage existing ones.

### 1. Add a Custom Attribute

In the Authgear Portal, go to **User Profile** and open the **Custom Attributes** tab. Click **Add New Attribute** to open the **Add Custom Attribute** page.

<figure><img src="../../.gitbook/assets/user-profile-custom-attributes.png" alt="Custom Attributes tab with Add New Attribute"><figcaption></figcaption></figure>

Enter the **Attribute Name**. It can contain only lowercase letters (`a-z`), digits (`0-9`) and underscores (`_`). It must start with a lowercase letter and must not end with an underscore.

Choose the **Attribute Type** that matches the data you expect. The type decides the input users see on their profile settings page, such as a text field or a dropdown.

<figure><img src="../../.gitbook/assets/user-profile-add-custom-attribute.png" alt="Add Custom Attribute page"><figcaption></figcaption></figure>

Click **Save** to add the attribute. A new custom attribute starts in the **Internal** access group: admins can edit it in the Portal, and it is hidden from your apps and from end-users.

### 2. Set Who Can Access a Custom Attribute

Next, decide who can see or change the attribute. Each attribute has an access level for three roles:

* **Portal**: admins, on the user's page under **User Management**.
* **App**: your apps, through the UserInfo endpoint.
* **User Settings**: the end-user, on the User Settings page.

In the **Custom Attributes** tab, choose an access group for the attribute, such as **Full Access** or **Admin Controlled**. To set each role yourself, choose **Custom**. Click **Save** to keep your changes. See [Access groups](access-user-profiles.md#access-groups) for what each group allows.

<figure><img src="../../.gitbook/assets/user-profile-access-group-menu.png" alt="Access group menu for a custom attribute"><figcaption></figcaption></figure>

**Note:** A role does not see an attribute that is **Hidden** for it. For example, if `post_code` is Hidden for the App role, the UserInfo response does not include `post_code`.

### 3. Edit Custom Attributes

In the **Custom Attributes** tab, click **Edit attributes**. On that page, you can change the name, options and validation rules of each custom attribute.

**Note:** You can't change the **Attribute Type** of an existing attribute. Instead, create a new attribute with the type you need and move the data to it. Then rename the old attribute and move it to the **Hidden** access group.

<figure><img src="../../.gitbook/assets/user-profile-edit-custom-attributes.png" alt="Edit attributes page"><figcaption></figcaption></figure>

### 4. Reorder Custom Attributes

The order of the list is the order in which custom attributes appear to users. To move an attribute, drag the handle next to it up or down in the **Custom Attributes** tab. You can't reorder attributes while the list is filtered or searched.

<figure><img src="../../.gitbook/assets/user-profile-custom-attributes.png" alt="Drag handles next to custom attributes"><figcaption></figcaption></figure>

### 5. Delete a Custom Attribute

You can't delete a custom attribute. To retire one, rename it and move it to the **Hidden** access group.
