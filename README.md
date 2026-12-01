# Beacon Order — customer online ordering (pickup)

**Card payment is live.** Customers pay by card at checkout (Square
Web Payments SDK); the Cloudflare Worker charges the card via Square
CreatePayment, and the paid order goes straight to the kitchen display
(`beacon-kds` polls the Worker's `/orders` endpoint). An order only
reaches the kitchen once it is paid — a failed payment saves nothing
and keeps the cart. There is no pay-at-pickup path on this site.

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
- Name + phone are required. "Pay & place order" opens a card form
  (Square Web Payments SDK — card details never touch this site).
  On "Pay", the card is tokenized and the Worker charges it; on
  success the order is saved on the device with paymentId and
  status "Paid" (order numbers start at #101, same as the POS) and
  the confirmation says "Paid by card — sent to the kitchen." On
  failure the error is shown and the cart stays intact, so the
  customer can fix the card and try again. A network drop while
  paying reuses the same idempotency key + card token, so Square
  replays the original payment instead of charging twice; a
  declined card mints a fresh key + token for the next attempt.
- "My orders" (top right) lists orders placed from this device.
  Paid orders show a green "Paid ✓" pill; anything unpaid shows
  "(preview)" and never reached the kitchen.

## Files

| File | What it is |
|---|---|
| `index.html` | Page structure (menu, cart, pickup form, modals, info section) |
| `style.css` | Mobile-first styling, dark red / cream / charcoal |
| `app.js` | Ordering engine (adapted from `beacon-pos/app.js`) + pickup scheduling |
| `menu.js` | Customer menu, all prices +3% (generated) |
| `modifiers.js` | Toppings/flavors/add-ins, all prices +3% (generated) |
| `build_data.py` | Regenerates `menu.js` + `modifiers.js` from the POS catalog |
| `order-test.js` | Test harness — `node order-test.js` (109 checks, all passing) |
| `logo.png` | Beacon logo (copied from `beacon-pos/`) |
| `worker.js` | Cloudflare Worker backend (Square CreatePayment + paid-order store) |
| `square-app.md` | Square app, Worker endpoints, checkout + idempotency notes |
| `README.md` | This file |

## How payment works

- `index.html` has a card-payment modal (`#pay-modal`, `#card-container`).
  The Square Web Payments SDK is loaded on demand when the modal opens.
- `app.js` `onPlaceOrder()` validates name/phone/pickup, then opens the
  card form. `onPayClick()` tokenizes the card, POSTs to the Worker
  `/pay` (`{sourceId, idempotencyKey, amountCents, subtotalCents,
  taxCents, orderId, number, customerName, customerPhone (E.164),
  pickupTime, items}`), and only on success saves the order locally
  with `paymentId` + status `"Paid"`.
- The Worker (`worker.js`) verifies the money math (lines sum to
  subtotal, tax = 6%, subtotal + tax = total), charges via Square
  CreatePayment (location `LECEVY8CH69FB`), and stores the paid order
  in KV `ORDERS` under `order:<orderId>`. The KDS polls
  `GET /orders?since=<ISO>`. `orderId` is `web-<device>-<number>`
  (globally unique — order numbers alone start at 101 on every
  device); `number` is the customer-facing order number the KDS shows.
- Deploy: the site is static (GitHub Pages). The Worker + secret
  (`SQUARE_ACCESS_TOKEN`) are deployed separately — see `square-app.md`.

## Phase 2 (deployed live Nov 30 — end-to-end test pending)

1. **Square card payment at checkout** — DONE (see above).
2. **Order routing to the kitchen display** — DONE: paid orders land
   in the Worker KV and `beacon-kds` polls `/orders` every 15s.
3. **Retire Square Online** — once this is live and tested, the
   Square Online store (beaconpizzaandtaphouse.com) can be turned
   off. Until then it stays up untouched. Still to do: end-to-end
   test (sandbox first, then a small live payment + refund).
