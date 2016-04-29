Welcome to the OP-SE2016-SILI wiki!

.htaccess
`<Files .htaccess>`    
`order allow,deny`    
`deny from all`    
`</Files>`    

`ErrorDocument 404 /~sili/404.html`    
`ErrorDocument 403 /~sili/403.html`    

`RewriteEngine on`    
`RewriteRule ^API-(.*)$ /~sili/content/api/APIController.php?request= [L]`    
`RewriteRule ^API/([^\.]+)$ /~sili/content/controllers/APIController.php?request= [L]`   

`RewriteCond %{REQUEST_FILENAME} !-f`    
`RewriteCond %{REQUEST_FILENAME} !-d`    
`RewriteRule ^(.*)$ /~sili/index.php?request=`    

`SetEnv SILI_DB_USER <DBUSER>`   
`SetEnv SILI_DB_PASS <DBPASS>`   
`SetEnv SILI_DB <DB>`    
`SetEnv SILI_COOKIE <COOKIE_RANDOM>`   
`SetEnv SLACKURL <SLACK_INCOMING_WEBHOOK_URL`   