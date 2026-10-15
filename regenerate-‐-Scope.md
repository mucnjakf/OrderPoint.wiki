## MVP scope

### Customer Web
- [x] Scan QR code from table
- [x] Browse menu by category
- [x] View list of items
- [x] View item details
- [x] Add/remove items to/from order
- [x] Add note per order
- [x] Create order
- [x] View live order status
- [x] Create a new order

### Bartender Web
- [x] Login
- [x] View incoming orders in real time
- [x] Filter orders by
- [x] View order details
- [x] Change order status

### Admin Web
- [x] Login
- [x] CRUD bartender
- [x] CRUD item
- [x] CRUD category
- [x] Read orders

----------------------------------------------

- [x] Customer app: tables managed in the Admin, with printable QR codes per table, so only real tables can order.
- [x] Table page with table editor layout in admin, bart then has a view map of those tables

- [x] Jos jedna app, da konobar ima mobilnu i klika narudzbu koja automatski dode na sank | maybe incorporate also payments etc and things not coming from orders customer app but coming from verbal orders, discuss with claude - whole bar company management system
- [x] Bartender app u sank app
- [x] Bartender app postaje aplikacija koju koriste konobari koji dolaze do ljudi
- [x] Jos jedna app na sanku koja radi ono kaj trenutno radi u mdu remaris
- [x] payment 
- [x] receipt
- [x] customer app should also be able to pay byu cash by going to register
- [x] inventory

## Post-MVP scope
- modularni monolit

---

combine bar i register app u register app - dont bring menu and my shift to register. everything else do. also ability to activate/deactivate categories and items.
u bartender app table map i my shift

---

admin
- stock
  - more spacing in stock table actions + view instead of clicking on row.
  - remove level dropdown because cards above filter
  - reorder button next to new stock item
- suppliers
  - filtering inputs are not aligned, search and sort have some spacing below.
- deliveries
  - record delivery form is broken delivered on and invoice number 

make sure button delete is disabled everywhere where the deletion wouldnt suceed. i dont want to have button enabled just to get a snackbar saying it cant be deleted.

trebaju li svi itemi dobiti recept kako to funkcionira