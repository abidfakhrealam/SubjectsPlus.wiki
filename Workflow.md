# Workflow

Optional status workflow for e-resources (*Admin → Workflow*).

* **Presets**: *Approval*, *E-resource lifecycle* (trial → active → renewal → cancelled), *Request & acquisition*.
* **Transitions**: buttons on the record page, each limited to a role (any records editor, e-resource manager,
  approver, admin), optionally requiring a comment and sending email.
* **Date rules**: e.g. *60 days before subscription end → Renewal due*, run by the [daily task](Daily-Tasks).
* **History** of every status change on the record.
* Records in a status that is not public are hidden from the A–Z list until they move to a public status.

Give reviewers the `approver` permission. The public form `subjects/request.php` ("Suggest an e-resource") creates
a hidden record in the first request status.

Status changes made with **Find & Bulk Edit** follow the same transitions and permissions.
