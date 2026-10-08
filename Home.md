TODO
- scalar API documentation
- add logging, observa, health checks etc. uzet iz codexa da gledam ytbere i implement + bookify i devhabit
- item status
- bartender status
- bulk actions

---

- update portfolio
- update readme.md
- osim ovog sto treba regenerirati, vidjeti jel treba jos sto

---

- CORS allows any origin. Nothing in a browser calls the API today; the Admin app calls it from the server. Should I remove CORS for now, or restrict it once the customer and bartender apps exist?
- Scalar/OpenAPI docs are public in every environment. Should they be Development-only?
- The Admin app has no /Error page. Outside Development, UseExceptionHandler("/Error") sends errors to a page that doesn't exist.
- Times show in UTC. CreatedAtUtc.ToString("G") displays UTC, not your local time. Do you want local time, and should it come from the server or the browser?
- The HttpClient name is a magic string. "OrderPointApi" appears in 3 places. Typed HttpClients are the recommended pattern, but switching changes a documented convention.

---

admin
- fmucnjak@orderpoint.hr
- fMucnjak123!


