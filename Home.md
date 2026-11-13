Welcome to the SubjectsPlus wiki!
# SubjectsPlus

SubjectsPlus is an open-source web application for the research-help side of a library website: **subject and
course research guides**, an **A–Z list of databases and e-resources**, a **staff directory**, **FAQs**, a
suggestion box (**TalkBack**) and videos. It was created at Ithaca College Library, developed for many years at
the University of Miami Libraries, and is released under the GNU GPL v2 or later.

This repository maintains the **4.7** line: security-hardened, running on PHP 8.1 – 8.5, MySQL 8.0 / 8.4 and
MariaDB 10.11+ in strict SQL mode, behind Apache 2.4 or Nginx, with a guided installer.

## Start here

| I want to… | Read |
|---|---|
| Install SubjectsPlus on a new server | [Installation](Installation) → [Web Server Setup](Web-Server-Setup) |
| Upgrade an existing site | [Upgrading](Upgrading) |
| Understand the admin area | [Administration](Administration) |
| Build research guides | [Guides](Guides) |
| Manage databases and e-resources | [Records and A–Z List](Records-and-A-Z-List), [Workflow](Workflow), [Off-campus Access](Off-campus-Access) |
| Let staff sign in with Microsoft / Google / SAML / SIP2 | [Staff Sign-in](Staff-Sign-in) |
| Connect another system | [REST API](REST-API) |
| Keep the site safe | [Security](Security), [Daily Tasks](Daily-Tasks) |
| Fix a problem | [Troubleshooting](Troubleshooting), [FAQ](FAQ) |
| Contribute code | [Development](Development), [Releasing](Releasing) |

## Current release

**4.7.1** — installer from the site root, Vendor / Publisher field, Find & Bulk Edit, user types, per-guide
permissions, audit log, API keys and rate limits, usage statistics, System Health, web upgrade wizard with
database backup, scheduled link checker, stricter Content-Security-Policy, accessibility fixes and signed release
archives. Downloads: [Releases](https://github.com/abidfakhrealam/SubjectsPlus/releases) · full list of changes: [CHANGELOG.md](https://github.com/abidfakhrealam/SubjectsPlus/blob/main/CHANGELOG.md).

## Requirements at a glance

| Component | Supported |
|---|---|
| PHP | 8.1, 8.2, 8.3, 8.4 (8.5 syntax-checked) with `pdo_mysql`, `mbstring`, `openssl`, `curl`, `gd`, `xml`, `json`, `fileinfo` |
| Database | MariaDB 10.11 / 11.x or MySQL 8.0 / 8.4 (strict modes supported) |
| Web server | Apache 2.4 with `.htaccess` (`AllowOverride All`) or Nginx + PHP-FPM |
| Staff browsers | current Chrome, Edge, Firefox, Safari |

Composer is **not** needed on the server: the PHP libraries ship in `lib/vendor`.
