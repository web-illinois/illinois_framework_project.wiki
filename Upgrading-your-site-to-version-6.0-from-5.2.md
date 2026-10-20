## Before updating your site
- **Make sure you have a backup of your site database and files.** If possible, test this upgrade out on a non-production site first.
- **Log in with the local admin account while performing the upgrade.**
- **Make sure you're on version 5.2.2 of the IL Drupal Framework before upgrading.** If you're not on the latest 5.2 release, it's recommended you update your site one minor version at a time (e.g. 5.0 -> 5.1 -> 5.2) using the [upgrade instructions](https://github.com/web-illinois/illinois_framework_project/blob/1.x/README.md#updating-your-site).
- Check that you're running at least PHP 8.3 under the Drupal status page at `/admin/reports/status`. The process below was tested using PHP 8.3
- If you use the module `simplesamlphp_auth` to log into your site, the steps below will remove it from your site. After upgrading your site using the steps below, please follow the steps in our [Entra ID Setup Instructions](Entra-ID-Authentication-Setup-and-Configuration) to enable campus login. 

# Steps to upgrade your site to version 6.0

1. Open a terminal and `cd` into your the directory where the Illinois Drupal Framework is installed. In cPanel, it's typically installed at `~/illinois_framework`.

2. If they are enabled, uninstall the `simplesamlphp_auth` and `externalauth` modules in Drupal either through the admin interface or `drush`:

       ./vendor/bin/drush pmu simplesamlphp_auth externalauth

2. Remove `simplesamlphp_auth` from your site's installation using `composer`:

       composer remove drupal/simplesamlphp_auth

2. Upgrade your site to version 6.0 of the framework by running the composer command below in the ~/illinois_framework directory:

       composer require web-illinois/illinois_framework_profile:^6.0 -W

3. Next, tell composer to update any other modules or components:

       composer update -W

4. Run through the normal Drupal update processes by running the following `drush` commands:

       ./vendor/bin/drush updb
       ./vendor/bin/drush cd-update
       ./vendor/bin/drush cr

5. **Your site should now be upgraded!** Check on your site and see if it's working.

6. After the upgrade is complete, you should uninstall the `history` module since it is deprecated:

       ./vendor/bin/drush pmu history

6. If you uninstalled `simplesamlphp_auth` above, you can enable campus login to your site using the [Entra ID authentication setup instructions](https://github.com/web-illinois/illinois_framework_project/wiki/Entra-ID-Authentication-Setup-and-Configuration).

7. Finally, the **Hero Section** paragraph is no longer supported in the Illinois Drupal Framework. We recommend that you convert any hero section paragraphs on your site to a different paragraph type and delete the "Hero Section" paragraph from your website.

**Congrats, your now running version 6 of the Illinois Drupal Framework!**
