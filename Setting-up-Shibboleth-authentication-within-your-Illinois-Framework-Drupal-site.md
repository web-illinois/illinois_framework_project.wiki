## SimpleSAML PHP 1.19 update / PHP 8 - updated 10/13/22
The release of PHP 8 required the update of SimpleSAMLPHP to version 1.19, which will require changes to the `~/illinois_framework/composer.json` file. First, the login loop error mentioned in the 1/12/22 update below is no longer required. Edit your `composer.json` and remove the line `simplesamlphp/saml2:4.2.4` under the `require` section.

Next, under the `repositories` section of your `composer.json`, you should see a line 

`"url": "/var/simplesamlphp-1.18"`

Change that line to 

`"url": "/var/simplesamlphp-1.19"`

Finally, save the changes to you `composer.json` and [update your website](https://github.com/web-illinois/illinois_framework_project#updating-your-site).

## Auto redirect to login - updated 3/4/22
The 2.1 release includes a plugin that will auto redirect users needing authentication to the login page.  Set this redirection to use the campus Shibboleth login, go to Admin Toolbar -> Configuration -> Basic site settings and update the "Path to user login form" field to "/saml_login". You go directly there using https://<your site>/admin/config/system/site-information.

## Login Loop Error - updated 1/12/22
** THESE INSTRUCTIONS NO LONGER APPLY **

We've been seeing some sites with Shibboleth authentication enabled have an issue where after logging in, they keep getting redirected and eventually see an error. The issue seems to come from an update to the simplesamlphp/saml2 library. Downgrading the version to 4.2.4 fixes the error. Do do that, from your project folder, run the command:

```bash
composer require simplesamlphp/saml2:4.2.4
```

Clear the cache on your site, and you should be able to log into your site again.

## Instructions to set up Shibboleth authentication

The Illinois Drupal Framework project has coordinated with the cPanel hosting team to make getting Shibboleth authentication as easy as possible.  Follow the steps below after [[installing the framework|Creating-a-cPanel-site-on-web.illinois.edu]] onto your cPanel site.  With the below configuration, any valid user with a NetID will be able to log into your site and automatically create an account. That user will not have any additional permissions such as editing rights. To give that user additional permissions, you will need to find them on the People admin page and assign them a role like administrator or editor.

1. Open up a cPanel Terminal session or SSH into your site
1. CD to your project directory _~/illinois_framework_
1. SimpleSAMLPHP is already set up and configured in cPanel on web.illinois.edu. The command below tells composer where to find it.
        
        composer config repositories.simplesamlphp '{"type": "path", "url": "/var/simplesamlphp-1.19"}'

1. Run the below command to fetch the Drupal module simpleSAMLphp Authentication which lets Drupal talk to the local Shib installation

        composer require drupal/simplesamlphp_auth:^3.2 -W

1. Log into your framework site as an administrator
1. From the admin toolbar, click on "Extend"
1. Search for "Simplesaml" in the list of modules
1. Click the box next to "SimpleSAMLphp Authentication"
1. Click the "Install" button at the bottom of the page
![Install button location](https://user-images.githubusercontent.com/56594946/132043539-74833b8b-9d2f-499c-8b35-c09e674db21c.PNG)
1. After installing the module, go to the configuration page by going to Configuration->People->SimpleSAMLphp Auth Settings
1. Click on the "User info and synching" tab
1. Set the first two fields to "uid" ("SimpleSAMLphp attribute to be used as unique identifier for the user" and "SimpleSAMLphp attribute to be used as username for the user"
1. Check "Automatically enable SAML authentication for existing users upon successful login" on the same page and click "Save Configuration"
![Configuration screenshot](https://user-images.githubusercontent.com/56594946/132044290-3bb9e81d-82cf-41cf-91f5-1770351705e4.PNG)
1. Click on the "Local Authentication" tab
1. Uncheck "Allow SAML users to set Drupal passwords" and click "Save Configuration"
![Screenshot](https://user-images.githubusercontent.com/56594946/132044492-07bb5f09-e8f3-4d91-ac77-a241e20855ff.PNG)
1. Click on the "Basic Settings" tab
1. Check "Activate authentication via SimpleSAMLphp"
1. Change "Federated Log In Link Display Name" to "University of Illinois Login" and click "Save Configuration"
![Screenshot](https://user-images.githubusercontent.com/56594946/132044734-e8b5158a-d168-485f-afb7-d25cce2bbe4e.PNG)
You should now be able to authenticate using the UIUC Shibboleth login system! If you go to /user/login for your site, you should see a "University of Illinois Login" button. Clicking on that will take you to the Shibboleth login page.
![Screenshot](https://user-images.githubusercontent.com/56594946/132045163-aa51f1b3-4bbb-4439-b778-98ac133e39ff.PNG)