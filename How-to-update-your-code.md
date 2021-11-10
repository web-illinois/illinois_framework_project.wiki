Security updates are regularly released for Drupal and its modules, so it's vital to keep your site updated. To update your code with the latest release of the illinois framework, open the terminal for your site, cd to the directory ~/illinois_framework, and run the following commands:

    composer update --with-all-dependencies --no-dev -o
    drush updb -y; drush cr; drush ccr; drush config-distro-update -y