# Development

```sh
git clone https://github.com/abidfakhrealam/SubjectsPlus.git && cd SubjectsPlus
npm ci && npx playwright install chromium
npm run build                                  # check the CSS / JS bundles
php phpstan.phar analyse                       # static analysis (level 1 + baseline)
```

## Browser tests (Playwright)

`tests/e2e/sp-e2e.cjs` installs SubjectsPlus through the wizard and checks ~160 things at desktop (1440×900) and
mobile (375×812) sizes: installer, editor, records, workflow, users, public pages, HTTP security checks and the
4.7.1 features.

```sh
php tools/install-code.php                     # on a test site without config.php
SP_BASE=http://localhost:8080 SP_INSTALL_CODE=… SP_DB_USER=… SP_DB_PASS=… SP_DB_NAME=… \
  node tests/e2e/sp-e2e.cjs --install
```

| Variable / option | Purpose |
|---|---|
| `SP_DB_ADMIN_USER` / `SP_DB_ADMIN_PASS` | let the wizard create the database and user |
| `SP_UPLOAD_CONFIG_TO` | test the read-only `config.php` download |
| `SP_SMTP_HOST` / `_PORT` / `_USER` / `_PASS` | test the installer's email test with a test mail server |
| `--only-4.7.1` | only the 4.7.1 feature checks on an installed site (`SP_ADMIN_PASS`) |
| `--install-only` | stop after installing |

Results: `tests/e2e/results/`.

## Continuous integration

`.github/workflows/ci.yml` on every push and pull request:

* `php -l` on PHP 8.1 – 8.5 (deprecations fail the job);
* PHPStan (new problems fail; old ones are in `phpstan-baseline.neon`);
* browser suite on Apache + PHP 8.3 + MariaDB 10.11 (existing database);
* browser suite on Nginx + PHP 8.4-FPM + MySQL 8.4 (database created by the wizard).

Dependabot opens weekly pull requests for Composer, npm and GitHub Actions. Composer updates change only
`composer.json` / `composer.lock`: also update `lib/vendor` (`composer install --no-dev`) in the same pull request,
because the server runs the files in `lib/vendor`.

## Code rules

* SQL: prepared statements only. `scrubData()` cleans HTML; it is **not** an escape for SQL or HTML attributes.
* Output: `sp_h()` for HTML, `sp_js()` for JavaScript.
* POST handlers: same-origin check is automatic for staff pages; add a token for forms.
* New database changes go into `tools/migrations.php` (they appear in *Admin → Upgrade*).
* New guide-editor endpoints must call `GuideAccess` before changing anything.
