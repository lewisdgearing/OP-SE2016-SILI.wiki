Welcome to the OP-SE2016-SILI wiki!

.htaccess
`<Files .htaccess>
order allow,deny
deny from all
</Files>

ErrorDocument 404 /~sili/404.html
ErrorDocument 403 /~sili/403.html

RewriteEngine on
RewriteRule ^API-(.*)$ /~sili/content/api/APIController.php?request=$1 [L]
RewriteRule ^API/([^\.]+)$ /~sili/content/api/APIControllerNew.php?request=$1 [L]

RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule ^(.*)$ /~sili/index.php?request=$1

SetEnv SILI_DB_USER <MYSQL_USER>
SetEnv SILI_DB_PASS <MYSQL_PASS>
SetEnv SILI_DB <MYSQL_DB>
SetEnv SILI_COOKIE <RANDOM_COOKIE_TOKEN>`