The deployment steps go like this:
-  git clone [ssd-w3-ng-code] wwwroot-[todays_date]
- cp -R [wwwroot] wwwroot-[todays_date]/wp
- cd [wwwroot]-[todays_date]
- vi ./wp/.htaccess
-- RewriteBase = /wp
-- save, exit
- touch .htaccess
- vi .htaccess
-- RewriteBase = /app
- check file permissions and ownership.  Probably need to sudo chown the files cloned with Git since shell user != httpd daemon user.  Ownership should be the same as wwwroot.  Use -R switch.  Read/write permissions should just be read.  There are 3+ proxy*.php files that probably need execute permission, not sure.  Permissions from wwwroot for wordpress should have copied over verbatim.
- cd ..
- mv [wwwroot] wwwroot-v1-BAK
- cp -R wwwroot-[todays_date] wwwroot
- check site with web browser

* Troubleshoot
- If proxy scripts don't work check path and URLs in app/js/services.js.
- Use developer toolbar to check proxy requests and responses.
- Wrong settings in RewriteBase will usually throw a 500 or 50x error.  Possible corrective action is to add/remove trailing slash, or try commenting it out by adding # as the first character in the line.

To rollback:
- mv wwwroot-v1-BAK [wwwroot]
