# Administration

The **Admin** menu is visible to staff with the *admin* permission.

| Page | What it does |
|---|---|
| Add New User / Manage Users | staff accounts, permissions, user type, password reset |
| Manage Guides, Guide Collections | guide ownership, visibility, collections |
| Departments, Sources, FAQ Collections | lists used across the site |
| Record Settings | formats, access restrictions, statuses, custom fields, **user types** |
| Workflow | e-resource workflow presets, transitions, date rules |
| Off-campus Access | proxy / access providers — see [Off-campus Access](Off-campus-Access) |
| Usage Statistics | views and clicks — see [Usage Statistics](Usage-Statistics) |
| API Clients | API keys — see [REST API](REST-API) |
| Audit Log | who changed what |
| System Health | everything to check in one list |
| Database Updates / Upgrade | apply updates, back up, record the version — see [Upgrading](Upgrading) |
| Config Site | the settings in `config.php` |

## Permissions

| Permission | Allows |
|---|---|
| `admin` | everything, including the Admin menu |
| `records` | Records and Guides modules |
| `allguides` | edit **any** guide (otherwise only guides you are an editor of) |
| `eresource_mgr` | delete records, import records |
| `approver` | workflow approvals |
| `faq`, `talkback`, `videos` | those modules |

**Who can edit a guide (4.7.1):** administrators, staff with `allguides`, and the guide's own editors (guide
settings → staff). Everyone else is refused in the editor *and* in every save request.

## User types

*Admin → Record Settings → User types*: Staff, Machine, Student and any you add. Each account has one type; types
marked **Public directory** appear on the public staff pages, in the staff API and in OAI. *Staff* is built in;
a type cannot be deleted while accounts use it.

## Audit Log

Records sign-ins (and failed attempts), sign-outs, permission changes, changes to users, records, guides, FAQs,
TalkBack and videos, every form sent to an Admin page (field names only — never values), bulk edits, API keys,
backups and upgrades. Filter by person, kind of change, object, text and dates; **Download CSV**.

## System Health

One list with a status per item: SubjectsPlus / PHP / database versions (with PHP security-support dates),
pending database updates, database size and time zone, PHP settings, writable folders, web-server protection,
installer state, leftover files, default salt, daily task and link-checker heartbeats, email (with **Send a test
email**), API, Content-Security-Policy and session settings, number of administrators.
