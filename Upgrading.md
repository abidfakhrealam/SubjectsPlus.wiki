# Upgrading

## From 4.7.0 or later (web upgrade wizard)

1. Copy the files of the new release over the old ones. Keep `control/includes/config.php`,
   `control/includes/.installed` and the folders `assets/users`, `assets/records`, `assets/images/guide_thumbs`.
2. Sign in as an administrator. A notice on every admin page links to **Admin → Upgrade** while database updates
   are waiting.
3. **Admin → Upgrade** walks you through:
   1. *Versions* — files on the server, last completed upgrade, waiting database updates, what is new;
   2. *Check the server* — PHP, extensions, folders, web-server protection;
   3. *Back up the database* — downloads a compressed SQL file (pure PHP, nothing stored on the server; you can
      leave out the usage-statistics rows);
   4. *Apply the database updates* — applies them and records the new version.
4. Check **Admin → System Health** and the [daily task](Daily-Tasks).

Restore a backup: `gunzip < subjectsplus-db-….sql.gz | mysql -u USER -p DATABASE`

## From older 4.x releases

1. Back up the database (`mysqldump --single-transaction subjectsplus > sp-backup.sql`) and the whole folder.
2. Unpack the new release into a **new folder**.
3. Copy `control/includes/config.php`, `assets/users/`, `assets/records/`, `assets/images/guide_thumbs/`,
   `subjects/.htaccess` (if used) and custom themes from the old site.
4. Add to the old `config.php` (above `?>`), all optional:
   ```php
   $sp_encryption_key = "PUT-A-LONG-RANDOM-STRING-HERE";   // php -r 'echo bin2hex(random_bytes(24)), "\n";'
   $sp_login_max_attempts   = 5;
   $sp_login_window_minutes = 15;
   ```
   Keep an existing `$cryptKey`. Replace `$api_key` if it is still the old public default.
5. Empty `assets/cache/`, make the writable folders writable.
6. Apply the database updates: **Admin → Upgrade** (or `php tools/migrate.php`; `--status` lists them).
7. Point the web server at the new folder and run the checks on [Troubleshooting](Troubleshooting).

Staff keep their passwords (old MD5 hashes are converted to bcrypt at the next sign-in).

Database updates are recorded in the table `jgu_schema_migration` (name kept so older sites are recognised).
