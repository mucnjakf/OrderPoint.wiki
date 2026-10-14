TODO

high

- customer app is not matching bartender app in bottom navigation bar - fix that, align to whats properly implemented

- Order lines show the item's current name and picture. Only the price is saved when the order is placed, so renaming "House Red" changes how past orders read.

- The guest app loads the menu once per visit. If a price changes during a long visit, the cart shows the old total while the bar charges the new price.

- The bartender lists load at most 50 orders per status. The Queue count stays correct. On a very busy day, a few finished orders could be missing from Done.

- Image uploads trust the declared file type. The bytes aren't checked. Only the admin can upload, so the risk is low.

- A deleted bartender who is still signed in gets "Bartender not found" on actions instead of being signed out. Deactivation is handled; deletion isn't.

- Guests can't cancel a pending order, and declined orders show no reason. A decline reason was left out on purpose earlier.

---

mid

- are there any ui/ux improvements?

---

low

- update readme.md
- osim ovog sto treba regenerirati, vidjeti jel treba jos sto
- update portfolio ili Op u minimalist i detaljnije case study a u mucnjakf nes drugo 

---

last

- lightweight ai
- bookify and devhabit things
- u modularni monolit
- payment - google pay, apple pay, paypal, manual
- receipt
- order review
- Customer app: tables managed in the Admin, with printable QR codes per table, so only real tables can order.

- maybe incorporate also payments and thing not coming from orders but coming from verbal orders, discuss with claude