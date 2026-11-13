# Security

## Reporting a vulnerability

Please do **not** open a public issue. Use GitHub's private reporting (*Security → Report a vulnerability*) —
see [SECURITY.md](https://github.com/abidfakhrealam/SubjectsPlus/blob/main/SECURITY.md).

## Hardening checklist

- [ ] HTTPS only, HSTS on, `$sp_force_https = TRUE`.
- [ ] `.htaccess` active (Apache `AllowOverride All`) or the Nginx server block in use — see [Web Server Setup](Web-Server-Setup).
- [ ] `control/includes/` read-only for the web server after installation.
- [ ] **Admin → System Health** shows no red items.
- [ ] Single sign-on with `$sp_auth_allowed_domains`; `$sp_auth_local = FALSE` once it works.
- [ ] As few administrators as possible; give `allguides` only to people who need it.
- [ ] One API key per application, with a rate limit; API off if unused.
- [ ] `display_errors = Off`, PHP error log watched.
- [ ] Daily database and `assets/` backups, restore tested.
- [ ] Optional: restrict `/control/` to campus / VPN addresses.

## Content-Security-Policy

| `$sp_csp` | Effect |
|---|---|
| `baseline` (default) | the web server's policy only (`object-src`, `base-uri`, `frame-ancestors`, `form-action`) |
| `report-only` | the strict policy is reported in the browser console, not enforced |
| `strict` | scripts, styles, fonts, connections and plug-ins only from the site and `$sp_csp_allow` (+ Google Analytics / reCAPTCHA when configured) |
| `off` | SubjectsPlus sends no policy |

Try `report-only` first, browse the public and staff pages with the browser console open, add any site you really
need to `$sp_csp_allow`, then switch to `strict`. Inline scripts are still allowed (SubjectsPlus 4 needs them).

## Verifying downloads

```sh
sha256sum -c SHA256SUMS.txt
gh attestation verify SubjectsPlus-4.7.1-stable.zip --repo abidfakhrealam/SubjectsPlus
```

`SubjectsPlus-sbom.cdx.json` (CycloneDX) lists the bundled PHP and JavaScript libraries and their versions.

## Known limitations

* CKEditor 4.22.1 is the last open-source CKEditor 4 (replacement planned).
* Staff-written HTML (boxes, descriptions, FAQ answers) is published as written — give editing rights to trusted
  staff only.
* Records, FAQ and TalkBack permissions are per module.

Full audit history: [docs/AUDIT-REPORT.md](https://github.com/abidfakhrealam/SubjectsPlus/blob/main/docs/AUDIT-REPORT.md).
