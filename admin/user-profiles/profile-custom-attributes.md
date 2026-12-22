---
description: >-
  Learn how to add custom attributes to user profiles and manage existing custom
  attributes
---

# Profile Custom Attributes

In Authgear, a user's profile includes two types of attributes.

The first is the standard attributes which are basically common profile fields such as Primary Email, Primary Phone, Username, Name, Birthday, etc that are present by default.

The second type is the custom attributes an Authgear user can set for their project. This allows you to add custom fields to the profiles of your users. For example, you can add a Post Code custom attribute to your Authgear so users can provide this data for their profile.

All custom attributes are returned in the [UserInfo](../../reference/apis/oauth-2.0-and-openid-connect-oidc/userinfo.md) response under the `custom_attributes` field.

In this post, you'll learn how to add new custom attributes to your Authgear project. You'll also learn how to manage existing custom attributes.

### 1. How to Add a New Custom Attribute

You can add new custom attributes to your project from the Authgear Portal. To do this, first, navigate to **User Profile** and open the **Custom Attributes** tab. Then, click on the **Add New Attribute** button to open the **Add Custom Attribute** page.

<figure><img src="../../.gitbook/assets/user-profile-custom-attributes.png" alt="Custom Attributes tab with Add New Attribute"><figcaption></figcaption></figure>

Enter the  **Attribute Name**, a valid attribute name should consist of lowercase letters (a-z), digits (0-9), and underscore (_) only, must start with lowercase letters (a-z), and NOT end with an underscore (\__).

Select the appropriate **Attribute Type** based on the type of data you expect users to enter in the custom attribute. The option you select will affect the type of input field (text field, dropdown, etc) users will see in their profile settings UI.

<figure><img src="../../.gitbook/assets/user-profile-add-custom-attribute.png" alt="Add Custom Attribute page"><figcaption></figcaption></figure>

Once you're done, click the **Save** button to add the new custom attribute. A new custom attribute starts in the **Internal** access group: admins can edit it in the Portal, and it is hidden from your apps and from end-users.

### 2. Set Who Can Access a Custom Attribute

Usually, the next key action to take after adding a new custom attribute will be to set who can access it. Access is set for three roles:

* **Portal**: Access control for the user profile attributes in Admin Portal > User Management.
* **App**: Access control for the user profile attributes in the UserInfo endpoint.
* **User Settings**: Access control for the user profile attributes in the End-user settings page.

To set the access for an attribute, navigate to **User Profile** in the Authgear Portal and open the **Custom Attributes** tab. Choose an access group, such as **Full Access** or **Admin Controlled**, for the attribute you wish to update, or choose **Custom** to set each role yourself. Click **Save** when you're done to keep the changes. See [Access groups](access-user-profiles.md#access-groups) for what each group allows.

<figure><img src="../../.gitbook/assets/user-profile-access-group-menu.png" alt="Access group menu for a custom attribute"><figcaption></figcaption></figure>

**Note:** An attribute that is **Hidden** for a role is not shown to that role. For example, if the `post_code` attribute is Hidden for the App role, the `post_code` field is not included in the UserInfo endpoint response.

### 3. Modify Custom Attributes

In the **Custom Attributes** tab, click **Edit attributes** to open a page where you can change the name, options and validation rules of your custom attributes.

**Note:** You can't modify the **Attribute Type** for an existing attribute. The alternative will be to create a new custom attribute with the new **Type** and migrate data from the old attribute to it. Also, rename the old attribute and move it to the **Hidden** access group to make it obsolete.

<figure><img src="../../.gitbook/assets/user-profile-edit-custom-attributes.png" alt="Edit attributes page"><figcaption></figcaption></figure>

### 4. Reorder Custom Attribute Position

You can set the order of how custom attributes appear in the UI.

To do that, in the **Custom Attributes** tab, drag the handle next to an attribute up or down to move the position. You can't reorder attributes while the list is filtered or searched.

<figure><img src="../../.gitbook/assets/user-profile-custom-attributes.png" alt="Drag handles next to custom attributes"><figcaption></figcaption></figure>

### 5. Delete Custom Attribute

Delete is not supported. Instead, you should change the name and move the attribute to the **Hidden** access group to make it obsolete.
