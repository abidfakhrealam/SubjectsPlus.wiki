# Web Server Setup

SubjectsPlus must not let browsers download its code or configuration. The release includes the rules for both
servers; the installer's requirement check (and **Admin → System Health**) tests that they are active.

## Apache 2.4

The shipped `.htaccess` files block `lib/`, `tools/`, configuration and source files, stop PHP in upload / cache
folders, close `assets/records/` and send security headers. They need `AllowOverride All`.

```sh
a2enmod rewrite headers proxy_fcgi setenvif && a2enconf php8.3-fpm
cp docs/server/apache-subjectsplus.conf /etc/apache2/sites-available/subjectsplus.conf   # edit names / paths
a2ensite subjectsplus && apachectl configtest && systemctl reload apache2
```

Pretty guide URLs (`/subjects/biology`): copy `subjects/.htaccess-default` to `subjects/.htaccess`, uncomment the
rules, set `RewriteBase`, turn on *mod_rewrite* in *Admin → Config Site*.

## Nginx

Nginx ignores `.htaccess`; use `docs/server/nginx-subjectsplus.conf`, which reproduces every rule (routing for
`/api/` and pretty URLs, 404 for dotfiles, code folders, LibGuides exports and non-public scripts, no script
execution in upload folders, security headers, HSTS, 24 MB uploads, PHP-FPM).

```sh
cp docs/server/nginx-subjectsplus.conf /etc/nginx/sites-available/subjectsplus   # server_name, root, certificates, PHP socket
ln -s /etc/nginx/sites-available/subjectsplus /etc/nginx/sites-enabled/
nginx -t && systemctl reload nginx
```

Sub-folder installs (`https://library.edu/sp/`): Apache needs no change; on Nginx prefix every `location` path
with the folder.

## PHP settings

```ini
display_errors = Off
log_errors = On
expose_php = Off
upload_max_filesize = 20M
post_max_size = 24M
max_execution_time = 120
session.cookie_httponly = On
session.use_strict_mode = On
session.cookie_secure = On     ; HTTPS-only sites
date.timezone = Asia/Kolkata   ; your time zone, same as the database server
```

## Check

These must answer **403 or 404**: `/control/includes/config.php`, `/lib/`, `/tools/migrate.php`,
`/assets/records/`, `/composer.json`, `/.git/config`.
