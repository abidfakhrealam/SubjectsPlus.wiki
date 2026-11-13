# Daily Tasks

`tools/workflow-daily.php` should run once a day as the web-server user. It:

* applies the workflow date rules (trial ends, renewals, reminders);
* sends the weekly guide-review reminders;
* checks a batch of links in public guides and records (scheduled link checker);
* removes audit-log entries older than `$sp_audit_retention_days`;
* records a heartbeat shown in **Admin → System Health**.

```cron
# /etc/cron.d/subjectsplus
15 6 * * *  www-data  php /var/www/subjectsplus/tools/workflow-daily.php >> /var/log/subjectsplus-daily.log 2>&1
```

Windows: *Task Scheduler → daily →* `C:\php\php.exe C:\inetpub\subjectsplus\tools\workflow-daily.php`

Try another date: `php tools/workflow-daily.php --date=2027-01-01`

## Other command-line tools

| Command | Purpose |
|---|---|
| `php tools/link-check.php [--batch=N] [-v] [--collect-only]` | run the link checker on its own (e.g. at night) |
| `php tools/migrate.php [--status]` | apply / list database updates |
| `php tools/install-code.php` | create the one-time install code (new sites) |

The scripts in `tools/` refuse to run from a browser.

## Backups

Take daily backups of the database and of `assets/users`, `assets/records`, `assets/images/guide_thumbs` and
`control/includes/config.php`, and test a restore now and then. **Admin → Upgrade** can download a database
backup at any time.
