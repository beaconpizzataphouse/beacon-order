# Beacon Order — customer online ordering (pickup)

**PREVIEW — not live for real customers yet.** Orders placed here are
saved on the customer's own device only. They do **not** reach the
kitchen, and there is no card payment yet — the customer pays at
pickup (card or cash).

## How to look at it

Open `index.html` in a browser (or serve this folder with any static
file server — no build step, no server code, works offline as plain
HTML/CSS/JS). Best on a phone: it is mobile-first.

## Prices — POS catalog + 3%

Every price comes from the Beacon POS catalog (Square Item Library
export, Nov 21 2026) **plus 3%**, rounded to the nearest cent with
integer-cents math. Online customers can only pay by card, so the
card processing cost is built into the online prices instead of a
separate surcharge (Square's surcharge tool does not work on online
orders).

- Classic Pepperoni 12" $18.95 → **$19.52**
- Build Your Own 12" $16.95 → **$17.46**
- Beacon Supreme 16" $29.95 → **$30.85**
- Boneless Wings 5 pc $7.99 → **$8.23**
- Ranch $0.50 → **$0.52**
- Salad Bar — To Go $13.99 → **$14.41**

Deliberate divergences from Square are kept, then +3% on top:
- Chicken Bacon Ranch half-pizza (GF 10") $3.10 → $3.19 (Square has $310.00 — a typo)
- Wing sauces on the side $0.50 → $0.52 (Square has $0.15)
- Soup Sour Cream extra $0.50 → $0.52 (custom, not from Square)

Tax is 6% on the subtotal, same as the POS. In-person / counter
prices are **not** changed — the +3% is online only.

Rebuild the data any time with `python3 build_data.py` (reads
`../beacon-pos/menu.js` + `modifiers.js`, filters, applies +3%,
writes `menu.js` + `modifiers.js`, and runs the spot-price checks).

## What's on the menu

Customer pickup menu only: 14 pizzas (12"/16"/18"/GF 10"), 9
sandwiches, 4 wings, 9 pastas, Salad Bar — To Go only, 14 apps &
sides, 2 soups, 2 desserts, and the "Soda & More" drinks only.
**No alcohol** (no draft, cans, bottled beer, pitchers, growlers,
wine, seltzers, cider, NA beer, kegs) and **no dine-in-only items**
(no All You Can Eat, no Single Serve salad). The duplicate
"Hot honey" $6.00 is dropped — only "Hot Honey" $4.00 is listed.
**Green Olives stays as a pizza topping** (owner's decision).

## How ordering works

- Category tabs + a search box that filters the whole menu by name.
- Tap a pizza → size picker → stepped modifier flow (sauce first,
  then toppings whole / left half / right half, then sauces on the
  side). Wings → flavor → celery → extras. Sandwiches → cheese →
  veggies → meats. Pasta → sauce → noodle → add-ins. Soup → one
  add-ons window. Same flow logic as the counter POS.
- Cart: on phones a fixed bottom bar shows item count + total; tap
  it to open the order sheet (quantity steppers, remove, notes per
  line, subtotal / 6% tax / total). On desktop the cart sits on the
  right like the POS.
- Pickup: day picker (today + next 3 open days) and 15-minute time
  slots during open hours. Winter hours: **closed Monday &
  Wednesday; Tue/Thu/Fri/Sat 12:00–9:00 PM; Sun 12:00–8:00 PM**.
  Today only offers times at least 25 minutes out. If today is
  closed, it defaults to the next open day.
- Name + phone are required. "Place order" saves the order on the
  device (order numbers start at #101, same as the POS) and shows a
  confirmation: order number, pickup day/time, items, total, and
  "Pay at pickup — we'll have it ready at your pickup time."
- "My orders" (top right) lists orders placed from this device.

## Files

| File | What it is |
|---|---|
| `index.html` | Page structure (menu, cart, pickup form, modals, info section) |
| `style.css` | Mobile-first styling, dark red / cream / charcoal |
| `app.js` | Ordering engine (adapted from `beacon-pos/app.js`) + pickup scheduling |
| `menu.js` | Customer menu, all prices +3% (generated) |
| `modifiers.js` | Toppings/flavors/add-ins, all prices +3% (generated) |
| `build_data.py` | Regenerates `menu.js` + `modifiers.js` from the POS catalog |
| `order-test.js` | Test harness — `node order-test.js` (77 checks, all passing) |
| `logo.png` | Beacon logo (copied from `beacon-pos/`) |
| `README.md` | This file |

## Phase 2 (not built yet)

1. **Square card payment at checkout** — Square Web Payments SDK
   in place of "pay at pickup".
2. **Order routing to the kitchen display** — send placed orders to
   `beacon-kds` (same order shape the KDS already reads) instead of
   localStorage, so the kitchen sees online orders like counter
   orders. The order object already matches the KDS shape; only the
   save step needs swapping.
3. **Retire Square Online** — once this is live and tested, the
   Square Online store (beaconpizzaandtaphouse.com) can be turned
   off. Until then it stays up untouched.
