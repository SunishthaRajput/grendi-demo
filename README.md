# Grendi demo

An interactive demo of **Grendi**, a clothing marketplace for Cameroon (thrift and new, individuals and wholesalers). It is a clickable preview for the founders, not the production app.

Open the live demo, then switch roles in the top bar. Each role has its own login:

| Role | Login (demo) | What to try |
| --- | --- | --- |
| Buyer | +237 6 70 12 34 56, SMS code 1234 | Browse **without an account** across Zone A (your city first, other cities marked "Intercity"), chat, make an offer, add to a **basket (one seller per basket)**, wishlist and WhatsApp share, sign in only to pay. Choose home delivery or a pickup shop, **Urgent (3 h)** in the city, or Klando intercity to a pickup shop. Pay with MTN MoMo / Orange Money (no cash on delivery), then **Validate the order** or **Report an issue**. Referral code in the profile |
| Seller | Pick a shop (individual or wholesaler), SMS code 1234 | Accept or counter offers, confirm, then hand over **at the door** (rider's pickup code) or through an errand worker at the **market pickup shop** (code 1). Sees the price minus 5% commission. Add a listing, change prices (wishlisted buyers get a price drop alert), **boost a listing** |
| Rider | +237 6 94 55 18 02, SMS code 1234 | Pick a vehicle (moto, car, taxi, **Klando** for intercity). Every rider sees every job, first to accept gets it. Collect at the door or the market pickup shop (code 2), drop at the buyer's pickup shop with the shopkeeper's **code 3**, or deliver home with the buyer's code **and a photo**. "Buyer unreachable" reroutes to the nearest pickup shop (Grendi pays the second trip) |
| Pickup shop | Pick a partner shop, SMS code 1234 | One tab: **yellow drop-offs** (parcels coming in, seller parcels to hand to riders) and **green collections** (hand over against the buyer's code 4). Earns 200 FCFA per parcel after collection. Opening days and hours shown. Uncollected after 5 days: returned to the seller ("Simulate 5 days") |
| Admin | ops@grendi.cm / demo2026 | KPIs (orders, sales, commission, Grendi Protection, boosts, late deliveries, active riders, users), **monthly Excel export**, **Merging** (parcels for the same pickup shop held up to 38 h, Force unfreeze, Grendi keeps the difference), live map, verification (seller ID + phone + storefront photo; rider ID, licence, vehicle photo, plate), ledger, disputes, riders, settings (all prices), team of 5 (2 full, 3 limited) |

**Who pays (agreed with the client 10 and 11 Dec 2026):** the buyer pays the items, the delivery (50 FCFA per km in the city, minimum 300; intercity by Klando 1,000 FCFA under 10 kg or 2,000 FCFA from 10 kg, weight estimated from the item type; Urgent +500), the 200 FCFA pickup-shop fee when collecting at a shop, and a 600 FCFA **Grendi Protection** fee per order (refunded if the order is cancelled or not delivered). The seller receives the item price minus a **5% commission**. The rider keeps the whole delivery fee. Grendi earns the commission, the Protection fee, boosts and the difference on merged trips.

**Payout rule:** the seller is paid only when the buyer validates the order, or automatically 48 hours after delivery with no reply. Reporting an issue (wrong, damaged or not as described, within 48 h) freezes the payment until the Grendi team decides. "Simulate 48 h" shows the automatic payout.

**Simplified in the demo:** two cities (Douala, Yaoundé) stand in for Zone A; Express (6 h, intercity under 80 km) is described but not bookable because those two cities are further apart; the code 1 hand-over at the market pickup shop is confirmed automatically; referral credit is shown, not applied.

**Live rider tracking:** once a rider accepts, the buyer, seller and rider each see the rider moving on a map of Douala, with distance and arrival time, first to the seller and then to the buyer. Everyone is notified on arrival. "Skip to arrival" jumps ahead during a presentation.

The guided panel on the left follows one order end to end and shows how long each step takes in simulated Douala time. French and English can be switched at any time. "Reset demo" starts over.

All people, shops and orders are fictional. Product photos are from [Unsplash](https://unsplash.com). Data is saved only in the viewer's browser.

Plain HTML, CSS and JavaScript, no build step. GitHub Pages deploys it from `main` through `.github/workflows/pages.yml`.
