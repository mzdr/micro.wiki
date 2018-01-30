There are various ways to go about this, but here are examples for Apache and Nginx.

**Apache** `.htaccess`

```apache
<IfModule mod_rewrite.c>
    RewriteEngine On

    # Allow any files or directories that exist to be displayed directly
    RewriteCond %{REQUEST_FILENAME} !-f
    RewriteCond %{REQUEST_FILENAME} !-d

    RewriteRule ^(.*)$ index.php [QSA,L]
</IfModule>
```

*Note*: If you have troubles with vhosts, maybe [this](http://tltech.com/info/rewriterule-in-htaccess-vs-httpd-conf/) will help you.

**Nginx** `nginx.conf`

```nginx
location / {
    try_files $uri /index.php;
}
```