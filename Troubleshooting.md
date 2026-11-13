# Troubleshooting

Start with **Admin → System Health**: most problems show up there with the fix.

| Symptom | Fix |
|---|---|
| Yellow "database update(s) … not applied" notice | *Admin → Upgrade* (or `php tools/migrate.php`) |
| Installer answers "Not found" | SubjectsPlus is already installed — that is intended. To reinstall delete `control/includes/config.php` **and** `control/includes/.installed` |
| Installer asks for a code you do not have | open `control/includes/install-code.php` on the server, or run `php tools/install-code.php` |
| Requirements: "Configuration files are protected — Fix" | Apache: `AllowOverride All`, `a2enmod rewrite headers`; Nginx: use the shipped server block |
| Editor behaves like the old version after an upgrade | empty `assets/cache/`, reload with Ctrl+F5 |
| "Cross-site request refused" (HTTP 403) | a form on another site posted to SubjectsPlus, or a proxy strips `Origin` / `Referer`; open SubjectsPlus from its own address |
| "You do not have permission to edit this guide" | ask an editor of the guide or an admin to add you (guide settings → staff), or get `allguides` |
| "Too many failed login attempts" | wait `$sp_login_window_minutes`, or delete that email's rows from `login_attempt` |
| Images / headshots do not upload | make `assets/users/` writable; raise `upload_max_filesize` / `post_max_size` |
| Email not sent | see [Email](Email); test in System Health |
| API answers 401 / 429 | wrong key / rate limit — see [REST API](REST-API) |
| A page is empty or cut off | PHP error log: failed SQL is logged as `SubjectsPlus query failed: …` |
| Link checker never runs | add the [daily task](Daily-Tasks); System Health shows its last run |

## Checks after installing or upgrading

- [ ] Sign in and out.
- [ ] Edit a guide: drag a box in, type in CKEditor, save, reload.
- [ ] Add a record; check it on the public A–Z page and that its link uses your proxy.
- [ ] Upload a headshot and an image in the editor.
- [ ] Open the public guide list, A–Z list, staff list, FAQ and TalkBack pages.
- [ ] `/control/includes/config.php`, `/lib/`, `/tools/migrate.php`, `/assets/records/`, `/composer.json`
      answer 403 / 404.
- [ ] No new `Fatal` / `Warning` lines in the PHP error log.
