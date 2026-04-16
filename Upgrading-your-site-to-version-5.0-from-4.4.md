## Before updating your site
- **Make sure you have a backup of your site database and files.** If possible, test this upgrade out on a non-production site first.
- Make sure you're on version 4.4.1 of the Illinois Drupal Framework. If you're not on the latest release, it's recommended you update your site one minor version at a time (e.g. 4.0 -> 4.1 -> 4.2 -> 4.3 -> 4.4) using the [upgrade instructions](https://github.com/web-illinois/illinois_framework_project/blob/1.x/README.md#updating-your-site).
- Check that you're running PHP 8 under the Drupal status page at `/admin/reports/status`. The process below was tested using PHP 8.3

# Steps to upgrade your site to version 5.0

1. Open a terminal and `cd` into your the directory where the Illinois Drupal Framework is installed. In cPanel, it's typically installed at `~/illinois_framework`.

2. There are a few modules that were removed in version 5.0 that you'll need to include in your site's composer.json file in order to upgrade. Start by running the composer command below to include the modules:

        composer require drupal/bootstrap5 drupal/scss_compiler drupal/ckeditor drupal/video_embed_wysiwyg

2. Upgrade your site to version 5.0 of the framework by running the composer command below in the ~/illinois_framework directory:

        composer require web-illinois/illinois_framework_profile:^5.0 -W

3. Now, tell composer to update any other modules or components:

        composer update -W

4. Run through the normal Drupal update processes by running the following `drush` commands:

        drush updb
        drush cd-update
        drush cr

5. **Your site should now be upgraded!** Check on your site and see if it's working.

6. After the upgrade is complete, there are some post-upgrade cleanup steps needed to remove the `bootstrap5` theme that's no longer used and modules that are no longer needed. Run the commands below to uninstall them from Drupal:

        drush theme:uninstall bootstrap5
        drush pmu scss_compiler ckeditor video_embed_wysiwyg video_embed_field

7. Finally, remove the `bootstrap5` theme and the modules we installed in step 1 from your composer.json:

        composer remove drupal/bootstrap5 drupal/scss_compiler drupal/ckeditor drupal/video_embed_wysiwyg
