Follow these steps to configure single sign-on between Microsoft Entra ID (formerly Azure AD) and Drupal using the `openid_connect` and `openid_connect_windows_aad` modules. This workflow uses token-based claims (`upn` and `email`).

**🚨 Important: You will need to be able to log into your site's local admin account to set up Entra ID login**

## Step 0: Add the `openid_connect_windows_aad` module to your site and enable it

1. Add the `openid_connect_windows_aad` module to your site using composer (it will also install the `openid_connect` module):

       composer require 'drupal/openid_connect_windows_aad:^2.0@beta'

1. Enable the module using Drush

       drush en openid_connect_windows_aad


---

## Step 1: Microsoft Entra ID App Registration

1. **Register the Application**
   * Go to the [Microsoft Entra admin center](https://entra.microsoft.com/) (or `portal.azure.com`).
   * Navigate to **Identity** > **Applications** > **App registrations** > **New registration**.
   * Enter a display name (e.g., `Drupal - My Site Name`).
   * Select **Accounts in this organizational directory only (Single tenant)**.
   * Leave **Redirect URI** blank for now (you will set this after generating the Drupal client machine name).
   * Click **Register**.

2. **Collect Client ID & Endpoints**
   * From the **Overview** screen, copy the **Application (client) ID**.
   * Click the **Endpoints** button in the top toolbar and copy:
     * **OAuth 2.0 authorization endpoint (v2.0)**
     * **OAuth 2.0 token endpoint (v2.0)**

3. **Generate a Client Secret**
   * Go to **Certificates & secrets** > **Client secrets** tab > **New client secret**.
   * Add a description, set an expiration window, and click **Add**.
   * **Copy the `Value` immediately** (it will be permanently masked once you leave the page).

4. **Configure Token Claims (Required for Email & UPN)**
   * Go to **Token configuration** in the left menu.
   * Click **Add optional claim**:
     * Select **ID** as the token type.
     * Check both **`email`** and **`upn`**.
     * Click **Add** (if prompted to enable required Microsoft Graph permissions, check the confirmation box and proceed).
   * Click **Add optional claim** again:
     * Select **Access** as the token type.
     * Check both **`email`** and **`upn`**.
     * Click **Add**.

---

## Step 2: Drupal Configuration

5. **Store the Secret in the Key Module**
   * In Drupal, go to **Configuration** > **System** > **Keys** (`/admin/config/system/keys`).
   * Click **Add key**.
   * **Key type:** `Authentication`
   * **Key provider:** Choose `Configuration`.
   * Paste the Entra ID secret value into the key field and click **Save**.

6. **Configure the OpenID Connect Client**
   * Go to **Configuration** > **People** > **OpenID Connect** (`/admin/config/people/openid-connect`).
   * Click **Add OpenID Connect client** (or edit an existing one).
   * Select the **Microsoft Azure AD** / **Windows Azure Active Directory** plugin.
   * Enter a descriptive **Name** and note the generated **Machine name** (e.g., `entra_id`).
   * Configure the settings:
     * **Client ID:** Paste the *Application (client) ID* from Step 2.
     * **Client secret:** Select the key created in Step 5.
     * **Allowed domains:** `https://login.microsoftonline.com`
     * **Authorization endpoint:** Paste the *OAuth 2.0 authorization endpoint (v2.0)*.
     * **Token endpoint:** Paste the *OAuth 2.0 token endpoint (v2.0)*.
     * **End Session endpoint:** Enter `https://login.microsoftonline.com/<Directory-ID>/oauth2/v2.0/logout`. Replace `<Directory-ID>` with the **Directory ID** value on your app registration homepage. It should match the authorization and token endpoints above, but ending in `/logout` instead of `/authorize` or `/token`
     * **User info endpoint configuration:** Select **Alternate or no user endpoint**.
     * **Alternate UserInfo endpoint:** **Leave this field completely blank.**
     * **Use Graph API otherMails property for email address:** Set to **OFF / Unchecked**.
     * **Subject key:** Set to `sub`.
   * Click **Save**.

7. **Copy the Redirect URL (Canonical Redirect URI)**
   * View the client edit page in Drupal. (https://\<your-domain\>/admin/config/people/openid-connect/<client_machine_name>/edit)

     At the bottom of this page is a value labled "Redirect URL".  Another name for this is the canonical redirect URI and is constructed as:
     ```text
     https://<your-domain>/openid-connect/<client_machine_name>
     ```
   * Copy this URL.

---

## Step 3: Microsoft Entra ID Authorize Redirect URI

8. **Add Platform & Redirect URI**
   * Return to your App Registration in [Microsoft Entra ID](https://entra.microsoft.com/).
   * Click **Authentication (Preview)** in the left menu.
   * Under the **Redirect URI configuration** tab, click the **+ Add Redirect URI** button
   * Select "Web" for the platform
   * Under **Redirect URIs**, paste the URI copied in Step 7:
     ```text
     https://<your-domain>/openid-connect/<client_machine_name>
     ```

---

## Step 4: Enable & Verify

9. **Enable Login**
    * In Drupal, go to **Configuration** > **People** > **OpenID Connect** > **Settings** tab.
    * Under the setting **OpenID buttons display in user login form** select one of the options other than "Hidden". This will show a button on the `/user/login` page that will let people log in using Entra ID.
10. **Automatically connect exiting users** - This will connect your Entra ID to the Drupal account if it exists
    * In Drupal, go to **Configuration** > **People** > **OpenID Connect** > **Settings** tab.
    * At the bottom of the page, expand the **Advanced** section
    * Toggle on the **Automatically connect existing users** setting and save
10. **(Optional) Enable auto login** - If you'd like to bypass the Drupal login page and have your users go directly to the Entra ID login, follow these steps:
    * In Drupal, go to **Configuration** > **People** > **OpenID Connect** > **Settings** tab.
    * Toggle on the **Autostart login process** setting.
11. **Clear Cache & Test**
    * Run `drush cr` or clear Drupal caches via the admin interface.
    * Open an incognito/private browser window, navigate to `/user/login`, and click the login button to verify the complete authentication loop.