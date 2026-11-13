# Off-campus Access

*Admin → Off-campus Access* builds the links patrons use from outside the campus.

1. **Add a provider** per service and replace the example address:

   | Service | Link template |
   |---|---|
   | EZproxy | `https://ezproxy.library.edu/login?url={url}` |
   | OpenAthens | `https://go.openathens.net/redirector/library.edu?url={url_enc}` |
   | RemoteXs / RemoteLog / other proxies | the vendor's login address with `{url}` or `{url_enc}` |
   | App / browser-extension services | no template; patrons see the note instead |

   `{url}` is the database address as-is, `{url_enc}` percent-encoded; a template without either is used as a prefix.
2. List the **domains** each provider handles, one per line (`jstor.org` also covers `www.jstor.org`).
3. Tick **Default** on the provider for all other restricted databases.
4. **Test a link** shows the exact address patrons will get.

Only records whose access restriction uses the access service are rewritten; links are never wrapped twice.
