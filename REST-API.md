# REST API

Read-only JSON (default) or XML. Off by default: turn it on in *Admin → Config Site* (`$api_enabled = TRUE`).

## Keys

Create **one key per application** in *Admin → API Clients*: name, requests per minute (0 = site default) and
allowed services. The key (`sp_…`) is shown **once**; only a hash is stored. Keys can be disabled or deleted at
any time; usage for the last 30 days is listed. The site key `$api_key` keeps working.

Send the key in a header (URLs end up in server logs):

```sh
curl -H "X-API-Key: sp_…" https://library.edu/api/database/letter/A
curl -H "Authorization: Bearer sp_…" https://library.edu/api/guides/type/Subject
```

or at the end of the URL: `…/key/<key>`.

## Services

| Request | Returns |
|---|---|
| `/api/database/letter/A` (`Num`, `All`) | databases by first letter |
| `/api/database/search/Science` | title search |
| `/api/database/subject_id/10` | databases of a subject |
| `/api/database/type/Reference` | by tag |
| `/api/database/vendor/EBSCO` | by vendor / publisher |
| `/api/guides/subject_id/22`, `/shortform/Nursing`, `/type/Subject`, `/type/Subject/active/1` | guides |
| `/api/staff/email/you@library.edu`, `/department/99`, `/personnel/all` | staff (public user types only) |
| `/api/talkback/startdate/2026-04-01/enddate/2026-04-30` | TalkBack comments |
| add `/max/10` | limit the number of results |
| add `/output/xml` | XML instead of JSON |

## Limits and errors

* `$api_rate_limit` per key per minute (default 120) and `$api_rate_limit_failed` per IP address for missing or
  wrong keys (default 20).
* Responses carry `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset`; over the limit: **429** with
  `Retry-After`.
* Errors are JSON: `{"error":{"status":403,"message":"…"}}` — 401 missing / wrong key, 403 service not allowed for
  this key, 404 unknown service, 405 not GET, 429 rate limit, 503 API switched off.
* Browser calls from other sites: `$api_cors_origins = array("https://www.library.edu");`
