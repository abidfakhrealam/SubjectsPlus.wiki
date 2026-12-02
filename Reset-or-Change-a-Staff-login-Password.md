# Reset or Change a Staff Password
 
Passwords are stored in the `staff` table as `password_hash()` hashes. Pick the method that fits your situation.
 
---
 
## 1. Change Your Own Password (logged in)
 
Open your staff profile in the admin area and use **Update Password**.
 
Password rules: at least one letter, one number, one special character, and at least 6 characters.
 
---
 
## 2. Forgotten Password (email working)
 
Open:
 
```text
https://your-server/control/forgotpassword.php
```
 
*(Sub-folder install: `http://your-server/sp/control/forgotpassword.php`)*
 
Enter your email address and follow the link sent to you. The link is valid for about three days.
 
> Requires outbound mail (SMTP / Sendmail) configured in the installer or **Admin → Config Site**.
 
---
 
## 3. Reset from the Server (no email)
 
Run as root on the server. Replace the password, email address, and database name.
 
```sh
HASH=$(php -r 'echo password_hash($argv[1], PASSWORD_DEFAULT);' 'NewPass#2026')
mariadb subjectsplus -e "UPDATE staff SET password='$HASH', active=1 WHERE email='admin@example.com';"
```
 
To find the account email:
 
```sh
mariadb subjectsplus -e "SELECT staff_id, email, active FROM staff;"
```
 
Then log in with that email and the new password, and change it again via **Update Password** if needed.
 
> On MySQL, use `mysql` instead of `mariadb`. If your database user needs credentials, add `-u <user> -p`.
 
---
 
## Troubleshooting
 
| Symptom | Cause | Fix |
| :--- | :--- | :--- |
| Reset email never arrives | Mail not configured | Use method 3, then set up SMTP in **Admin → Config Site** |
| Login fails after reset | Account inactive or wrong email | Check `active = 1` and the email in the `staff` table |
| Login loops back to the login page | `session.cookie_secure = On` on a plain-HTTP site | Set it `Off` in the PHP-FPM `php.ini` and restart PHP-FPM |