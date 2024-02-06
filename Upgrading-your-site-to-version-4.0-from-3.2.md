# Steps to upgrade your site to version 3.0
0. Make sure you have a backup of your site and (if possible) test this upgrade out on a non-production/dev site first.

1. Log in to your site using the local `admin` account. If you don't know your admin account's password, you can use `drush upwd admin <password>` to change it. You need to be logged in as admin to be able to run the ./update.php script later.

1. Start by making sure you're on the latest release of the framework. If you're not on the latest release, it's recommended you update your site one minor version at a time (e.g. 3.0 -> 3.1 -> 3.2) using the [upgrade instructions](https://github.com/web-illinois/illinois_framework_project/blob/1.x/README.md#updating-your-site).

2. There's currently a bug in the `simplesaml/saml2` package, and it needs to be set to version `4.6.10` for Shib authentication to work. If you have Shibboleth authentication enabled on your site, run the command below to set your version.
```bash
composer require simplesamlphp/saml2:4.6.10
```

3. Check if the `devel` or `kint` modules are installed on your site. If they are, uninstall them.

4. Uninstall the modules RDF, Quickedit, and TB Megamenu:
```bash
./vendor/bin/drush pmu rdf quickedit tb_megamenu
```

5. (If you have Shibboleth authentication enabled on your site) Copy the your configuration settings for the SimpleSAMLPHP_Auth module at `/admin/config/people/simplesamlphp_auth` somewhere safe. Next, uninstall the `simplesamlphp_auth` and `externalauth` modules:
```bash
./vendor/bin/drush pmu simplesamlphp_auth externalauth
```

6. Uninstall the bootstrap4 theme. If you get an "unknown theme" error, that's OK.
```bash
./vendor/bin/drush thun bootstrap4
```

7. Update the `devel` module to version 5.0:
```bash
composer require --dev drupal/devel:^5.0
```

8. Remove the `kint` module
```bash
composer remove --dev kint-php/kint
```

9. Remove the old SimpleSAMLPHP modules:
```bash
composer remove drupal/simplesamlphp_auth
composer config --unset repositories.simplesamlphp
```

10. Change the default directory permissions to writable. 
```bash
chmod 755 ~/illinois_framework/docroot/sites/default
```

11. Upgrade your site to version 4.0 of the framework by running the below composer command in the ~/illinois_framework directory:
```bash
COMPOSER_MEMORY_LIMIT=-1 composer require web-illinois/illinois_framework_profile:^4.0 -o -W
```

12. (If your site uses Shibboleth login) Re-install the `simplesamlphp_auth` module
```bash
composer require 'drupal/simplesamlphp_auth:^4.0' -W
composer config repositories.simplesamlphp '{"type": "path", "url": "/var/simplesamlphp-2.1.0"}'
composer update -W
```

14. Update your site by going to `<yourSiteURL>/update.php`. Continue through the prompts and you should see roughly 56 pending updates to apply.
NOTE: Trying to run Drupal's database update by running `drush updb` will likely throw an error about certain themes not being installed.

15. Run the distribution update config sync command:
```bash
./vendor/bin/drush config-distro-update -y
```

16. Re-enable the SimpleSAMLPHP module and configure it using the same settings you noted from before.

Congratulations, you should now be upgraded to 4.0!