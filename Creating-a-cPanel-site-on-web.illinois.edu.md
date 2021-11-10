1. From the cPanel dashboard, open up Terminal (or SSH into your site if you prefer)
1. Run the below command from your home (~) directory
1. Access the site at _\<your domain prefix\>_.web.illinois.edu

`composer create-project --remove-vcs --no-dev --repository="{\"url\": \"https://github.com/web-illinois/illinois_framework_project.git\", \"type\": \"vcs\"}" web-illinois/illinois_framework_project:1.x-dev illinois_framework`

Congrats! You should now have a Illinois Framework Drupal site!

_Be sure to take note of the admin password displayed at the end of the script_
## Extra information:
* The files for your site are stored in the ~/illinois_framework directory
* Files uploaded to the site are stored in ~/illinois_framework/docroot/sites/default/files
* The MySQL database username and password is stored in ~/.my.cnf
* If you lose/forget your admin password, you can reset it with drush using the command `drush upwd admin "NEWPASSWORD"`
* You can set up Shibboleth authentication to your Illinois Framework site using the instructions below