# Installation & Web Server Setup
 
Installation runs in the browser through the **installer wizard**. It checks the server, can create the database for you, lets you choose the administrator password, and switches itself off for good once finished.
 
---
 
## 1. Get the Files
 
Download `SubjectsPlus-<version>-stable.zip` (or `.tar.gz`) from [Releases](https://github.com/abidfakhrealam/SubjectsPlus/releases) using `wget`:
 
```sh
wget https://github.com/abidfakhrealam/SubjectsPlus/releases/download/v4.7.1/SubjectsPlus-4.7.1-stable.zip
unzip SubjectsPlus-4.7.1-stable.zip -d /var/www
 
# Or use the .tar.gz archive instead:
# wget https://github.com/abidfakhrealam/SubjectsPlus/releases/download/v4.7.1/SubjectsPlus-4.7.1-stable.tar.gz
# tar -xzf SubjectsPlus-4.7.1-stable.tar.gz -C /var/www
 
mv /var/www/SubjectsPlus-4.7.1-stable /var/www/sp
cd /var/www/sp
sudo chown -R www-data:www-data .
chown -R www-data:www-data assets/cache assets/users assets/records assets/images
chmod -R 775 assets/cache assets/users assets/records assets/images
```
 
> **Note on `control/includes/`:** It may stay **read-only** (recommended): the wizard then offers `config.php` as a download for you to upload. If you want the wizard to write `config.php` directly, make `control/includes/` writable (`0775`) for `www-data` during installation only.
 
---
 
## 2. Web Server & PHP Setup
 
SubjectsPlus must not let browsers download its source code, configuration, or restricted files. The release includes sample configurations for both web servers, and the installer's requirement check (along with **Admin → System Health**) tests that restrictions are active.
 
### PHP-FPM
 
Both sample configurations use PHP-FPM. Install the distribution's default PHP version and start it:
 
```sh
apt install php-fpm php-cli php-mysql php-mbstring php-xml php-curl php-gd php-zip php-intl
PHPV=$(php -r 'echo PHP_MAJOR_VERSION.".".PHP_MINOR_VERSION;')   # e.g. 8.3; used below
systemctl enable --now php$PHPV-fpm
ls /run/php/   # should show php-fpm.sock
```
 
### Apache 2.4
 
Shipped `.htaccess` files protect `lib/`, `tools/`, configuration and source files, block PHP execution in upload/cache folders, restrict `assets/records/`, and send security headers. They require `AllowOverride All`.
 
```sh
a2enmod rewrite headers ssl proxy_fcgi setenvif && a2enconf php$PHPV-fpm   # ssl only for HTTPS
cp docs/server/apache-subjectsplus.conf /etc/apache2/sites-available/subjectsplus.conf   # edit ServerName, DocumentRoot, paths, and PHP socket
a2dissite 000-default   # otherwise requests by IP go to the default site
a2ensite subjectsplus && apachectl configtest && systemctl reload apache2
```
 
**HTTP-only / sub-folder example** (such as `http://127.0.0.1/sp/` for testing or an internal network):
 
```apache
<VirtualHost *:80>
    ServerName localhost
    ServerAlias 127.0.0.1
    DocumentRoot /var/www/html
    Alias /sp /var/www/sp
 
    <Directory /var/www/sp>
        Options -Indexes +FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>
 
    <DirectoryMatch "^/var/www/sp/(lib|tools|build|tests|docs|assets/records|control/lti_controller)/">
        Require all denied
    </DirectoryMatch>
 
    <Directory /var/www/sp/assets/users>
        <FilesMatch "\.(php\d?|phtml|phar|pht|cgi|pl|py|sh)$">
            Require all denied
        </FilesMatch>
    </Directory>
 
    <FilesMatch "\.php$">
        SetHandler "proxy:unix:/run/php/php-fpm.sock|fcgi://localhost"
    </FilesMatch>
 
    ErrorLog  ${APACHE_LOG_DIR}/subjectsplus-error.log
    CustomLog ${APACHE_LOG_DIR}/subjectsplus-access.log combined
</VirtualHost>
```
 
Over plain HTTP, set `session.cookie_secure = Off` and leave *Always use HTTPS* unchecked in the wizard, or login will fail.
 
For pretty guide URLs (such as `/subjects/biology`): copy `subjects/.htaccess-default` to `subjects/.htaccess`, uncomment the rewrite rules, set `RewriteBase`, and enable *mod_rewrite* in **Admin → Config Site**.
 
### Nginx
 
Nginx ignores `.htaccess`; use `docs/server/nginx-subjectsplus.conf`, which covers `/api/` and pretty URL routing, blocks dotfiles, code directories, LibGuides exports, and non-public scripts, prevents script execution in upload folders, sets security headers and HSTS, allows 24 MB uploads, and connects to PHP-FPM.
 
```sh
cp docs/server/nginx-subjectsplus.conf /etc/nginx/sites-available/subjectsplus   # edit server_name, root, TLS certs, and PHP socket
ln -s /etc/nginx/sites-available/subjectsplus /etc/nginx/sites-enabled/
nginx -t && systemctl reload nginx
```
 
For sub-folder installs (such as `/sp/`): on Apache, add `Alias /sp /var/www/sp` (see example above) and in `subjects/.htaccess` set `RewriteBase /sp/subjects/` and `ErrorDocument 404 /sp/subjects/blank-404.php`; on Nginx, prefix every `location` path with the sub-folder.
 
### Recommended PHP Settings
 
With PHP-FPM, set these in `/etc/php/$PHPV/fpm/php.ini`, then run `systemctl restart php$PHPV-fpm`.
 
```ini
display_errors = Off
log_errors = On
expose_php = Off
upload_max_filesize = 20M
post_max_size = 24M
max_execution_time = 120
session.cookie_httponly = On
session.use_strict_mode = On
session.cookie_secure = On     ; HTTPS sites only — set Off if served over plain HTTP
date.timezone = UTC            ; set to your server and database time zone, e.g. Asia/Kolkata
```
 
### Directory Permissions Reference
 
| Path | Purpose | Required Permission |
| :--- | :--- | :--- |
| `control/includes/` | Writing `config.php` during installation (if auto-saved) | Folder read-only (`0755`) after install, `config.php` `0640`; temporary `0775` only if wizard writes file |
| `assets/images/` & `assets/images/guide_thumbs/` | Guide images, banners, and thumbnails | Writable by `www-data` (`0775`) |
| `assets/users/` | Staff profile photos and user directories | Writable by `www-data` (`0775`) |
| `assets/cache/` & `assets/records/` | Cache files and repository/record files | Writable by `www-data` (`0775`); web access restricted via server rules |
 
### Optional Services & CLI Tools
 
* **Outbound Mail (SMTP / Sendmail):** Required for password recovery emails and administrative notifications.
* **Git & Composer:** Helpful if tracking the repository directly or managing dependencies from the CLI.
---
 
## 3. Open the Site & Obtain the Install Code
 
1. Open `https://your-server/` (or `/control/installer/`; for a sub-folder install, `http://your-server/sp/`). A fresh installation launches the installer wizard automatically.
2. On the first screen, enter a **one-time install code** so unauthorized visitors cannot run setup against a database:
   * If `control/includes/` is writable, **the wizard generates** `control/includes/install-code.php` and displays its path—open the file and copy the code between the quotes.
   * Or run (as root, since `control/includes/` is root-owned), then let the web server read the file:
```sh
sudo php tools/install-code.php
sudo chown www-data control/includes/install-code.php
```
 
   *(On WampServer: `C:\wamp64\bin\php\php8.x\php.exe tools\install-code.php`)*
   * Or create `control/includes/install-code.php` manually:
```php
<?php return 'a-phrase-of-at-least-12-characters';
```
 
   * For container deployments, set the `SP_INSTALL_CODE` environment variable.
### Troubleshooting
 
| Symptom | Cause | Fix |
| :--- | :--- | :--- |
| *404 Not Found* | Request served by Apache's default site, or wrong URL | `a2dissite 000-default`; check `apache2ctl -S`; for sub-folder installs use `/sp/` |
| *503 Service Unavailable* | PHP-FPM not installed or not running | Install/start PHP-FPM; socket in `SetHandler` must match `ls /run/php/` |
| `Could not write …/install-code.php (permissions?)` | `control/includes/` is root-owned | Run as root, then `chown www-data control/includes/install-code.php` |
| Login loops back to the login page | `session.cookie_secure = On` on a plain-HTTP site | Set it `Off` in the FPM `php.ini` and restart PHP-FPM |
 
---
 
## 4. Wizard Steps & Database Setup
 
| Step | What Happens |
| :--- | :--- |
| **Install code** | Enter the one-time installation code. |
| **Requirements** | Checks PHP version and extensions, writable directories, upload limits, `display_errors`, HTTPS, and live HTTP denial for `control/includes/` and `lib/`. Red items block installation and show remediation hints. |
| **Database** | Use an existing empty database, **or** select *Create the database and user for me* and supply a database administrator account (used once during setup and not stored). |
| **Site & administrator** | Confirms site URL (proxy-aware), *Always use HTTPS*, site/library name, and admin name, email, and password (12+ characters). |
| **Options** | Configures SMTP (with *Send a test message*), off-campus access (EZproxy, OpenAthens, or other), and optional sample content. |
| **Install** | Creates schema tables, applies migrations, writes or provides `config.php`, removes the install code, and disables the installer. |
 
### Manual Database Creation
 
If creating the database and user manually instead of using the wizard option:
 
```sql
CREATE DATABASE subjectsplus CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'subjectsplus'@'localhost' IDENTIFIED BY 'a-long-random-password';
GRANT ALL PRIVILEGES ON subjectsplus.* TO 'subjectsplus'@'localhost';
FLUSH PRIVILEGES;
```
 
> **MariaDB socket auth note:** On Debian/Ubuntu, MariaDB `root` often authenticates via local socket. To use *Create the database and user for me*, create a temporary superuser:
> ```sql
> CREATE USER 'spsetup'@'localhost' IDENTIFIED BY 'temporary-strong-password';
> GRANT ALL ON *.* TO 'spsetup'@'localhost' WITH GRANT OPTION;
> FLUSH PRIVILEGES;
> ```
> Drop it after setup:
> ```sql
> DROP USER 'spsetup'@'localhost';
> ```
 
---
 
## 5. Post-Installation Checklist & Security Verification
 
* **Installer lock-down:** Once finished, the installer returns *404 Not Found* automatically. (Re-running setup requires removing both `control/includes/config.php` and `control/includes/.installed`.)
* **Clean up install code:** Delete `control/includes/install-code.php` if it remains after setup.
* **Lock `config.php`:**
```sh
chown -R root:root control/includes
chmod 755 control/includes
chown root:www-data control/includes/config.php
chmod 640 control/includes/config.php
```
 
* **Schedule background tasks:** Configure the [Daily Tasks](Daily-Tasks) job.
* **Review health & admin settings:** Open **Admin → System Health** and resolve any flagged items; add staff accounts (**Admin → Users**), off-campus proxy domains, and SSO if applicable.
* **Sample content (optional):** If enabled, sample items include *Getting Started with Research* (public guide), *Course Guide Template* (hidden), DOAJ / PubMed / Google Scholar (A–Z list), and a sample FAQ—edit or remove them as needed.
* **External secrets (optional):** Sensitive values (`SP_DB_HOST`, `SP_DB_PORT`, `SP_DB_NAME`, `SP_DB_USER`, `SP_DB_PASSWORD`, `SP_SALT`, `SP_ENCRYPTION_KEY`, `SP_API_KEY`, `SP_SMTP_PASSWORD`) can be supplied via environment variables or an external `.env` file referenced by `SP_ENV_FILE`.
### Verify Restricted Paths Return 403 or 404
 
Test that browsers cannot access sensitive files or directories directly:
 
* `/control/includes/config.php`
* `/lib/`
* `/tools/migrate.php`
* `/assets/records/`
* `/composer.json`
* `/.git/config`