# Installation

Installation runs in the browser through the **installer wizard**. It checks the server, can create the database
for you, lets you choose the administrator password and switches itself off for good when it has finished.

## 1. Get and check the files

Download `SubjectsPlus-<version>-stable.zip` (or `.tar.gz`) from [Releases](https://github.com/abidfakhrealam/SubjectsPlus/releases).

```sh
unzip SubjectsPlus-4.7.1-stable.zip -d /var/www
mv /var/www/SubjectsPlus-4.7.1-stable /var/www/subjectsplus
cd /var/www/subjectsplus
chown -R root:root .
chown -R www-data:www-data assets/cache assets/users assets/records assets/images/guide_thumbs
```

Windows (PowerShell): `Get-FileHash .\SubjectsPlus-4.7.1-stable.zip -Algorithm SHA256` and compare with
`SHA256SUMS.txt`.

`control/includes/` may stay **read-only** (recommended): the wizard then offers `config.php` as a download for
you to upload. If you want the wizard to save it, make the folder writable during installation only.

## 2. Web server

Point Apache or Nginx at the folder — see [Web Server Setup](Web-Server-Setup).

## 3. Open the site

Open `https://your-server/` (or `/control/`). A new site goes straight to the wizard.

## 4. Install code

The first page asks for a one-time code, so a stranger who finds the site before you cannot install it against
their own database. Only someone who can read the server's files can get it:

* if `control/includes/` is writable, **the wizard creates the code** in `control/includes/install-code.php` and
  shows the path — open that file (file manager, FTP, editor, `cat`) and copy the code between the quotes;
* or run `sudo -u www-data php tools/install-code.php` in the SubjectsPlus folder
  (WampServer: `C:\wamp64\bin\php\php8.x\php.exe tools\install-code.php`);
* or create the file yourself: `<?php return 'a-phrase-of-at-least-12-characters';`
* containers: set the environment variable `SP_INSTALL_CODE`.

## 5. Wizard steps

| Step | What happens |
|---|---|
| Install code | enter the code |
| Requirements | PHP version and extensions, writable folders, upload limit, `display_errors`, HTTPS, and a live test that `control/includes/` and `lib/` cannot be downloaded. Red items block the installation and show the fix |
| Database | use an existing empty database, **or** tick *Create the database and user for me* and give a database administrator account (used once, never stored) |
| Site & administrator | site address (detected, proxy-aware), *Always use HTTPS*, site / library name, the administrator's name, email and **password of your choice** (12+ characters) |
| Options | SMTP server with *Send a test message*, off-campus access (EZproxy / OpenAthens / other), sample content |
| Install | creates the tables, applies every database update, writes (or offers) `config.php`, deletes the install code, switches the installer off |

Creating the database by hand instead:

```sql
CREATE DATABASE subjectsplus CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'subjectsplus'@'localhost' IDENTIFIED BY 'a-long-random-password';
GRANT ALL PRIVILEGES ON subjectsplus.* TO 'subjectsplus'@'localhost';
```

MariaDB on Debian / Ubuntu lets `root` sign in only through the local socket. For *create for me*, make a
temporary administrator and drop it afterwards:
`CREATE USER 'spsetup'@'localhost' IDENTIFIED BY '…'; GRANT ALL ON *.* TO 'spsetup'@'localhost' WITH GRANT OPTION;`

## 6. After installing

* Nothing to delete — the installer answers *404 Not found* and runs no code from now on. (To reinstall you
  would have to delete both `control/includes/config.php` and `control/includes/.installed`.)
* If `control/includes/` was read-only, delete `control/includes/install-code.php` if it is still there
  (admins see a reminder).
* Make `control/includes/` read-only:
  `chown -R root:root control/includes && chown root:www-data control/includes/config.php && chmod 640 control/includes/config.php`
* Add the [daily task](Daily-Tasks).
* Open **Admin → System Health** and fix anything red.
* Add staff (*Admin → Users*), off-campus access domains, single sign-on if used.

**Sample content** (optional): a public guide *Getting Started with Research*, a hidden *Course Guide Template*,
DOAJ / PubMed / Google Scholar on the A–Z list and an FAQ — edit or delete them like any other content.

**Secrets outside `config.php`** (optional): `SP_DB_HOST`, `SP_DB_PORT`, `SP_DB_NAME`, `SP_DB_USER`,
`SP_DB_PASSWORD`, `SP_SALT`, `SP_ENCRYPTION_KEY`, `SP_API_KEY`, `SP_SMTP_PASSWORD` from environment variables or a
`.env` file outside the web root (`SP_ENV_FILE` to choose its location).


## 4. Filesystem & Directory Permissions

The web server user (`www-data` on Ubuntu/Debian) requires write access to the following paths during setup and daily operation:

| Path | Purpose | Required Permission |
| :--- | :--- | :--- |
| `control/includes/` | Writing `config.php` during installation | Writable during setup (`0775`) |
| `assets/images/` | Guide images, banners, and uploaded media | Writable (`0775`) |
| `assets/users/` | Staff profile photos and user directories | Writable (`0775`) |

> **Post-Installation Security:** Once the web installer completes, restrict `control/includes/config.php` to read-only (`chmod 0640 control/includes/config.php`) and remove or restrict web access to `control/installer/`.

---

## 5. Optional Services & CLI Tools

- **Outbound Mail (SMTP / Sendmail):** Required for password recovery emails and administrative notifications.
- **Git & Composer:** Recommended if deploying directly from the [`abidfakhrealam/SubjectsPlus`](https://github.com/abidfakhrealam/SubjectsPlus) repository or managing PHP dependencies via CLI.