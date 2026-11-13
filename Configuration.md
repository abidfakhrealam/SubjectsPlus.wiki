# Configuration

Settings live in `control/includes/config.php` (written by the installer). Most can be changed in
**Admin → Config Site**; the newer ones are set by editing the file (defaults apply when a line is missing).
Defaults and comments are in `control/includes/config-default.php`.

## Frequently changed

| Setting | Default | Meaning |
|---|---|---|
| `$BaseURL` | detected | site address, ends with `/` |
| `$sp_force_https` | `FALSE` | redirect every `http://` request to `https://` |
| `$administrator`, `$administrator_email` | — | shown in footers, receives TalkBack / requests |
| `$email_host`, `$email_port`, `$email_smtp_auth`, `$email_username`, `$email_password` | — | SMTP server for all email |
| `$subjects_theme` | `""` | public theme: `""` (default), `splux`, `custom` |
| `$sp_brand` | — | name, logo, colours, favicon of the public pages |
| `$sp_debug` | `FALSE` | show PHP messages (test servers only) |

## Added in 4.7.1

| Setting | Default | Meaning |
|---|---|---|
| `$api_rate_limit` | `120` | API requests per minute per key (0 = no limit) |
| `$api_rate_limit_failed` | `20` | per minute per IP address with a missing / wrong key |
| `$api_cors_origins` | `array()` | web sites allowed to call the API from a browser |
| `$sp_audit_retention_days` | `730` | audit-log entries kept (0 = forever) |
| `$stats_anonymise_ip` | `TRUE` | shorten visitor IP addresses before storing them |
| `$stats_skip_bots` | `TRUE` | do not count crawlers and monitors |
| `$link_check_batch` | `300` | links checked per run |
| `$link_check_interval_days` | `7` | days between checks of one link |
| `$link_check_timeout` | `10` | seconds per request |
| `$sp_csp` | `"baseline"` | `baseline`, `report-only`, `strict` or `off` — see [Security](Security) |
| `$sp_csp_allow` | Google Fonts | other sites allowed by the strict policy |
| `$libguides_url` | example | LibGuides site guides are imported from |
| `$libguides_xml_path` | `""` | full path of the LibGuides XML export (outside the web folder) |

## Sign-in and security

`$sp_auth_providers`, `$sp_auth_allowed_domains`, `$sp_auth_local` — see [Staff Sign-in](Staff-Sign-in).
`$sp_login_max_attempts`, `$sp_login_window_minutes` — login throttling.
`$sp_encryption_key` — encrypts optional staff personal data.
`$omit_user_columns` — hide personal-data fields you do not collect.

## Public interface languages

```php
$sp_public_language        = 'en';
$sp_public_languages       = array( 'en' => 'English', 'hi' => 'हिन्दी' );
$sp_public_language_switch = TRUE;
```

Translations: `assets/locale/<code>/public.php`. A Hindi translation is included; copy it to add a language.
