# FAQ

**Do I need Composer on the server?**
No. The PHP libraries are included in `lib/vendor`.

**Do I need to delete `control/installer/` after installing?**
No. Since 4.7.1 the installer switches itself off for good and runs no code.

**Can I install in a sub-folder like `https://library.edu/sp/`?**
Yes. Apache needs no change; on Nginx prefix the `location` paths.

**Which PHP version should I use?**
8.3 or 8.4. PHP 8.1 is past its security-support date (System Health tells you).

**Can SubjectsPlus run on Windows (WampServer / XAMPP / IIS)?**
Yes for testing; for a live site prefer Linux with Apache or Nginx.

**How do I back up?**
*Admin → Upgrade → Download database backup*, or `mysqldump`; also back up `assets/users`, `assets/records`,
`assets/images/guide_thumbs` and `config.php`. See [Daily Tasks](Daily-Tasks).

**Why is a working database link shown as "restricted" by the link checker?**
The site refused the checker (login, IP-based access, bot protection). It usually works for your users.

**Can students or machines have accounts that do not appear in the staff directory?**
Yes — give them a user type without *Public directory* (*Admin → Record Settings → User types*).

**How do other systems read our database list?**
With the [REST API](REST-API) — create a key per application.

**Where is the list of changes?**
`CHANGELOG.md` in the repository and on the Releases page.
