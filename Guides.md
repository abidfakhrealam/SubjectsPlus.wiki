# Guides

## The editor

* Tabs (top or side), sections with 11 column layouts plus custom widths.
* Boxes: rich text (CKEditor 4.22), link lists, database lists, book lists, RSS, video, FAQs, subject specialists,
  catalogue / discovery search boxes and more. Boxes can be **linked** between guides.
* **Show / hide dates** per box (box ⚙ → *Show on the public page: From / Until*).
* **Templates**: guide settings → *Template*; *Start from a template, or copy an existing guide* lists them first.
* **Analytics** panel: views, tab / box / link / database clicks, Excel export.
* **Check** panel: accessibility problems (alt text, link text, headings, tables, contrast) and
  *Mark as reviewed today*.

## Guide Health (Guides → Guide Health)

| Tab | Shows |
|---|---|
| Reviews | review due dates per guide; reminders go to owners weekly while overdue (`$sp_guide_review_months`, default 6) |
| Accessibility | problems in every guide, downloadable |
| **Broken links** | links in public guides and A–Z records that failed twice in a row, with *Check again* and *Ignore*. Editors see their own guides, admins everything |

Links are checked by the [daily task](Daily-Tasks), a batch at a time, each link about once a week. *Restricted*
means the site refused the checker (login, IP-based access or bot protection) — such links usually work for users.
Addresses on private networks are never requested.

## Who can edit

Administrators, staff with `allguides`, and the guide's editors. Add co-editors in the guide settings.

## Importing from LibGuides

Export your guides from LibGuides (XML), save the file **outside the web folder** and set `$libguides_xml_path`
in `config.php` (and `$libguides_url` to your LibGuides address), then use *Guides → LibGuides importer*.
