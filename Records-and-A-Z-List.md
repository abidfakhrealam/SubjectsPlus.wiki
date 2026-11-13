# Records and the A–Z List

A **record** is a database or e-resource. It has a title, alternate title, prefix, **Vendor / Publisher**,
description, internal notes, one or more locations (URL, format, access restriction, status, *show in A–Z*),
subjects, and any custom fields defined in *Admin → Record Settings*.

## Vendor / Publisher (4.7.1)

* On the record form (with suggestions from vendors already used).
* Public A–Z list: shown under each database, a **By vendor** list (`databases.php?letter=byvendor`) and a vendor
  dropdown next to the format / subject dropdowns; the A–Z search also finds vendors.
* REST API: `vendor` field and `/api/database/vendor/NAME`.
* Excel / CSV import-export: column `Vendor / Publisher` (KBART `publisher_name` is read too).
* Usage Statistics: clicks per vendor.

## Find & Bulk Edit (Records → Find & Bulk Edit)

Search by title, alternate title, vendor, URL or record ID; filter by vendor (or *no vendor*), status, format,
access restriction, A–Z display and subject; sort; tick records and change them together:

* status (follows the [Workflow](Workflow) permissions),
* vendor / publisher (empty removes it),
* format, access restriction,
* show in / hide from the A–Z list,
* add to a subject,
* delete (e-resource managers; type `DELETE` to confirm).

Every bulk change is written to the Audit Log.

## Record Settings

*Admin → Record Settings*: formats, access restrictions (each with a link **behaviour**: direct, through the
access service, campus only…), statuses (which are public, which one new records get), custom fields (text,
dropdown, checkboxes, date, number, money, link, file — required / public) and user types. Values in use are
retired rather than deleted.

Files attached to records are stored in `assets/records/` (closed to browsers) and served by
`control/records/field_file.php` to staff, or to everyone when the field is public and the record is in a public
status.

## Import & Export (Records → Import & Export)

Excel or CSV (preview before anything is written), KBART title lists, monthly usage reports, guides, staff and
FAQs. Importing records needs the e-resource manager or admin permission.
