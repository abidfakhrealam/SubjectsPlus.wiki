# Email

SubjectsPlus sends email for TalkBack, workflow transitions and date rules, guide-review reminders, "recommend
delete" requests, the link report and test messages.

## Set up

Set the SMTP server in the installer (*Options*) or in *Admin → Config Site*:

```php
$email_host      = 'smtp.office365.com';
$email_port      = '587';
$email_smtp_auth = 'true';
$email_username  = 'library-web@library.edu';
$email_password  = '…';          // or the SP_SMTP_PASSWORD environment variable
$administrator_email = 'library-web@library.edu';
```

Test it with **Admin → System Health → Send a test email**.

TalkBack sends email only when *Use Email* is turned on in *Admin → Config Site*
(`$talkback_use_email = TRUE`); set `$talkback_subject_line` for your own subject.

## Common problems

| Symptom | Fix |
|---|---|
| "Could not authenticate" | user name / password, or the account needs SMTP AUTH enabled (Office 365: per mailbox) |
| "Could not connect to SMTP host" | host / port, firewall to port 587 or 465 |
| Gmail refuses the password | use an app password or an SMTP relay |
| Nothing arrives, no error | check spam; the From address must be allowed to send through that server |
