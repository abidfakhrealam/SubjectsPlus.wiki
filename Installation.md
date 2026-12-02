<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Installation &amp; Web Server Setup</h1>
<p>Installation runs in the browser through the <strong>installer wizard</strong>. It checks the server, can create the database for you, lets you choose the administrator password, and switches itself off for good once finished.</p>
<hr>
<h2>1. Get the Files</h2>
<p>Download <code>SubjectsPlus-&lt;version&gt;-stable.zip</code> (or <code>.tar.gz</code>) from <a href="https://github.com/abidfakhrealam/SubjectsPlus/releases">Releases</a> using <code>wget</code>:</p>
<pre><code class="language-sh">wget https://github.com/abidfakhrealam/SubjectsPlus/releases/download/v4.7.1/SubjectsPlus-4.7.1-stable.zip
unzip SubjectsPlus-4.7.1-stable.zip -d /var/www

# Or use the .tar.gz archive instead:
# wget https://github.com/abidfakhrealam/SubjectsPlus/releases/download/v4.7.1/SubjectsPlus-4.7.1-stable.tar.gz
# tar -xzf SubjectsPlus-4.7.1-stable.tar.gz -C /var/www

mv /var/www/SubjectsPlus-4.7.1-stable /var/www/sp
cd /var/www/sp
chown -R root:root .
chown -R www-data:www-data assets/cache assets/users assets/records assets/images
chmod -R 775 assets/cache assets/users assets/records assets/images
</code></pre>
<blockquote>
<p><strong>Note on <code>control/includes/</code>:</strong> It may stay <strong>read-only</strong> (recommended): the wizard then offers <code>config.php</code> as a download for you to upload. If you want the wizard to write <code>config.php</code> directly, make <code>control/includes/</code> writable (<code>0775</code>) for <code>www-data</code> during installation only.</p>
</blockquote>
<hr>
<h2>2. Web Server &amp; PHP Setup</h2>
<p>SubjectsPlus must not let browsers download its source code, configuration, or restricted files. The release includes sample configurations for both web servers, and the installer's requirement check (along with <strong>Admin → System Health</strong>) tests that restrictions are active.</p>
<h3>Apache 2.4</h3>
<p>Shipped <code>.htaccess</code> files protect <code>lib/</code>, <code>tools/</code>, configuration and source files, block PHP execution in upload/cache folders, restrict <code>assets/records/</code>, and send security headers. They require <code>AllowOverride All</code>.</p>
<pre><code class="language-sh">a2enmod rewrite headers proxy_fcgi setenvif &amp;&amp; a2enconf php8.3-fpm   # match your installed PHP version
cp docs/server/apache-subjectsplus.conf /etc/apache2/sites-available/subjectsplus.conf   # edit ServerName, DocumentRoot, and paths
a2ensite subjectsplus &amp;&amp; apachectl configtest &amp;&amp; systemctl reload apache2
</code></pre>
<p>For pretty guide URLs (such as <code>/subjects/biology</code>): copy <code>subjects/.htaccess-default</code> to <code>subjects/.htaccess</code>, uncomment the rewrite rules, set <code>RewriteBase</code>, and enable <em>mod_rewrite</em> in <strong>Admin → Config Site</strong>.</p>
<h3>Nginx</h3>
<p>Nginx ignores <code>.htaccess</code>; use <code>docs/server/nginx-subjectsplus.conf</code>, which covers <code>/api/</code> and pretty URL routing, blocks dotfiles, code directories, LibGuides exports, and non-public scripts, prevents script execution in upload folders, sets security headers and HSTS, allows 24 MB uploads, and connects to PHP-FPM.</p>
<pre><code class="language-sh">cp docs/server/nginx-subjectsplus.conf /etc/nginx/sites-available/subjectsplus   # edit server_name, root, TLS certs, and PHP socket
ln -s /etc/nginx/sites-available/subjectsplus /etc/nginx/sites-enabled/
nginx -t &amp;&amp; systemctl reload nginx
</code></pre>
<p>For sub-folder installs (such as <code>/sp/</code>): Apache typically needs no path prefix change; on Nginx, prefix every <code>location</code> path with the sub-folder.</p>
<h3>Recommended PHP Settings</h3>
<pre><code class="language-ini">display_errors = Off
log_errors = On
expose_php = Off
upload_max_filesize = 20M
post_max_size = 24M
max_execution_time = 120
session.cookie_httponly = On
session.use_strict_mode = On
session.cookie_secure = On     ; HTTPS-only sites
date.timezone = UTC            ; set to your server and database time zone, e.g. Asia/Kolkata
</code></pre>
<h3>Directory Permissions Reference</h3>

Path | Purpose | Required Permission
-- | -- | --
control/includes/ | Writing config.php during installation (if auto-saved) | Folder read-only (0755) after install, config.php 0640; temporary 0775 only if wizard writes file
assets/images/ & assets/images/guide_thumbs/ | Guide images, banners, and thumbnails | Writable by www-data (0775)
assets/users/ | Staff profile photos and user directories | Writable by www-data (0775)
assets/cache/ & assets/records/ | Cache files and repository/record files | Writable by www-data (0775); web access restricted via server rules


<h3>Manual Database Creation</h3>
<p>If creating the database and user manually instead of using the wizard option:</p>
<pre><code class="language-sql">CREATE DATABASE subjectsplus CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'subjectsplus'@'localhost' IDENTIFIED BY 'a-long-random-password';
GRANT ALL PRIVILEGES ON subjectsplus.* TO 'subjectsplus'@'localhost';
FLUSH PRIVILEGES;
</code></pre>
<blockquote>
<p><strong>MariaDB socket auth note:</strong> On Debian/Ubuntu, MariaDB <code>root</code> often authenticates via local socket. To use <em>Create the database and user for me</em>, create a temporary superuser:</p>
<pre><code class="language-sql">CREATE USER 'spsetup'@'localhost' IDENTIFIED BY 'temporary-strong-password';
GRANT ALL ON *.* TO 'spsetup'@'localhost' WITH GRANT OPTION;
FLUSH PRIVILEGES;
</code></pre>
<p>Drop it after setup:</p>
<pre><code class="language-sql">DROP USER 'spsetup'@'localhost';
</code></pre>
</blockquote>
<hr>
<h2>5. Post-Installation Checklist &amp; Security Verification</h2>
<ul>
<li>
<p><strong>Installer lock-down:</strong> Once finished, the installer returns <em>404 Not Found</em> automatically. (Re-running setup requires removing both <code>control/includes/config.php</code> and <code>control/includes/.installed</code>.)</p>
</li>
<li>
<p><strong>Clean up install code:</strong> Delete <code>control/includes/install-code.php</code> if it remains after setup.</p>
</li>
<li>
<p><strong>Lock <code>config.php</code>:</strong></p>
<pre><code class="language-sh">chown -R root:root control/includes
chmod 755 control/includes
chown root:www-data control/includes/config.php
chmod 640 control/includes/config.php
</code></pre>
</li>
<li>
<p><strong>Schedule background tasks:</strong> Configure the <a href="https://claude.ai/chat/Daily-Tasks">Daily Tasks</a> job.</p>
</li>
<li>
<p><strong>Review health &amp; admin settings:</strong> Open <strong>Admin → System Health</strong> and resolve any flagged items; add staff accounts (<strong>Admin → Users</strong>), off-campus proxy domains, and SSO if applicable.</p>
</li>
<li>
<p><strong>Sample content (optional):</strong> If enabled, sample items include <em>Getting Started with Research</em> (public guide), <em>Course Guide Template</em> (hidden), DOAJ / PubMed / Google Scholar (A–Z list), and a sample FAQ—edit or remove them as needed.</p>
</li>
<li>
<p><strong>External secrets (optional):</strong> Sensitive values (<code>SP_DB_HOST</code>, <code>SP_DB_PORT</code>, <code>SP_DB_NAME</code>, <code>SP_DB_USER</code>, <code>SP_DB_PASSWORD</code>, <code>SP_SALT</code>, <code>SP_ENCRYPTION_KEY</code>, <code>SP_API_KEY</code>, <code>SP_SMTP_PASSWORD</code>) can be supplied via environment variables or an external <code>.env</code> file referenced by <code>SP_ENV_FILE</code>.</p>
</li>
</ul>
<h3>Verify Restricted Paths Return 403 or 404</h3>
<p>Test that browsers cannot access sensitive files or directories directly:</p>
<ul>
<li><code>/control/includes/config.php</code></li>
<li><code>/lib/</code></li>
<li><code>/tools/migrate.php</code></li>
<li><code>/assets/records/</code></li>
<li><code>/composer.json</code></li>
<li><code>/.git/config</code></li>
</ul></body></html><!--EndFragment-->
</body>
</html># Installation & Web Server Setup

Installation runs in the browser through the **installer wizard**. It checks the server, can create the database for you, lets you choose the administrator password, and switches itself off for good once finished.

---

## 1. Get the Files

Download `SubjectsPlus-<version>-stable.zip` (or `.tar.gz`) from [[Releases](https://github.com/abidfakhrealam/SubjectsPlus/releases)](https://github.com/abidfakhrealam/SubjectsPlus/releases) using `wget`:

```sh
wget https://github.com/abidfakhrealam/SubjectsPlus/releases/download/v4.7.1/SubjectsPlus-4.7.1-stable.zip
unzip SubjectsPlus-4.7.1-stable.zip -d /var/www

# Or use the .tar.gz archive instead:
# wget https://github.com/abidfakhrealam/SubjectsPlus/releases/download/v4.7.1/SubjectsPlus-4.7.1-stable.tar.gz
# tar -xzf SubjectsPlus-4.7.1-stable.tar.gz -C /var/www

mv /var/www/SubjectsPlus-4.7.1-stable /var/www/sp
cd /var/www/sp
chown -R root:root .
chown -R www-data:www-data assets/cache assets/users assets/records assets/images
chmod -R 775 assets/cache assets/users assets/records assets/images
```

> **Note on `control/includes/`:** It may stay **read-only** (recommended): the wizard then offers `config.php` as a download for you to upload. If you want the wizard to write `config.php` directly, make `control/includes/` writable (`0775`) for `www-data` during installation only.

---

## 2. Web Server & PHP Setup

SubjectsPlus must not let browsers download its source code, configuration, or restricted files. The release includes sample configurations for both web servers, and the installer's requirement check (along with **Admin → System Health**) tests that restrictions are active.

### Apache 2.4

Shipped `.htaccess` files protect `lib/`, `tools/`, configuration and source files, block PHP execution in upload/cache folders, restrict `assets/records/`, and send security headers. They require `AllowOverride All`.

```sh
a2enmod rewrite headers proxy_fcgi setenvif && a2enconf php8.3-fpm   # match your installed PHP version
cp docs/server/apache-subjectsplus.conf /etc/apache2/sites-available/subjectsplus.conf   # edit ServerName, DocumentRoot, and paths
a2ensite subjectsplus && apachectl configtest && systemctl reload apache2
```

For pretty guide URLs (such as `/subjects/biology`): copy `subjects/.htaccess-default` to `subjects/.htaccess`, uncomment the rewrite rules, set `RewriteBase`, and enable *mod_rewrite* in **Admin → Config Site**.

### Nginx

Nginx ignores `.htaccess`; use `docs/server/nginx-subjectsplus.conf`, which covers `/api/` and pretty URL routing, blocks dotfiles, code directories, LibGuides exports, and non-public scripts, prevents script execution in upload folders, sets security headers and HSTS, allows 24 MB uploads, and connects to PHP-FPM.

```sh
cp docs/server/nginx-subjectsplus.conf /etc/nginx/sites-available/subjectsplus   # edit server_name, root, TLS certs, and PHP socket
ln -s /etc/nginx/sites-available/subjectsplus /etc/nginx/sites-enabled/
nginx -t && systemctl reload nginx
```

For sub-folder installs (such as `/sp/`): Apache typically needs no path prefix change; on Nginx, prefix every `location` path with the sub-folder.

### Recommended PHP Settings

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

1. Open `https://your-server/` (or `/control/`). A fresh installation launches the installer wizard automatically.
2. On the first screen, enter a **one-time install code** so unauthorized visitors cannot run setup against a database:
   * If `control/includes/` is writable, **the wizard generates** `control/includes/install-code.php` and displays its path—open the file and copy the code between the quotes.
   * Or run (as root, since `control/includes/` is root-owned):

     ```sh
     sudo php tools/install-code.php
     ```

     *(On WampServer: `C:\wamp64\bin\php\php8.x\php.exe tools\install-code.php`)*
   * Or create `control/includes/install-code.php` manually:

     ```php
     <?php return 'a-phrase-of-at-least-12-characters';
     ```

   * For container deployments, set the `SP_INSTALL_CODE` environment variable.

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

* **Schedule background tasks:** Configure the [[Daily Tasks](https://claude.ai/chat/Daily-Tasks)](Daily-Tasks) job.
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