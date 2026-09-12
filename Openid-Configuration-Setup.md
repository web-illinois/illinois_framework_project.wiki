There are two main components that must be configured for proper functioning of the UIUC Microsoft Entrata/Azure based single sign-on solution.

**Microsoft Azure/Entrata <https://portal.azure.com>**

- Controls for the Azure Apps Registration is accessed at the url <https://portal.azure.com> which resolves to this url <https://portal.azure.com/#home>
- The individual implementing the solution should following steps to reach the registration section.
  - On the page that has the heading **Azure services** choose the button labled Microsoft Entra ID
  - From the screen that follows, use the left menu to navigate to Manage 🡪 App Registratons.
  - On the screen that follows (App Registration) the individual may choose to create a "New Registration" **OR** Edit an existing registration that has already been established. Exisiting registrations appear in the lower portion of the window.
![alt](url)

This documentation provides instructions for setting the configuration of an existing or new registration. [Azure Portal Documentation](https://www.drupal.org/docs/extending-drupal/contributed-modules/contributed-module-documentation/openid-connect-microsoft-azure-active-directory-client/settings-in-azure-portal). Intruction _**10. on this page is incorrect for our environment. At UIUC this instruction should be followed: _10\. In the menu on the left, under_ **_API Permissions_**_, add_ Microsoft Graph _-> "User.Read"._ (Do not use User.Read.All).**_

**Settings in OpenID Connect configuration in Drupal**

- One the configuration has been set for portal.azure.com. The site itself can now be configured to use Entrata to reach the University's Single Sign-on process for logged in access to the Drupal site.
- Please follow these instructions to configure the site for use of Openid. [OpenID Connect configuration in Drupal](https://www.drupal.org/docs/extending-drupal/contributed-modules/contributed-module-documentation/openid-connect-microsoft-azure-active-directory-client/settings-in-openid-connect-configuration-in-drupal)
- Additionally, In order for the site to return to the home page after a user has logged out, please input the url for the site into the field "End Session endpoint"