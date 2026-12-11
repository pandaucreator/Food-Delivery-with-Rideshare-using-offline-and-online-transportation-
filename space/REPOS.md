# Repos connected to this space

The Food Delivery and Rideshare space is a guide hub. It does not copy these
projects' code — it links to them, explains how they fit together, and shows
how to run them on Android, iOS, and the web.

## Food delivery

| Project | Repo | What it is |
|---|---|---|
| Enatega | https://github.com/enatega/food-delivery-multivendor | Open-source multivendor food delivery: customer, rider, store and admin apps plus web. Frontend is open source; the backend/API is a separately licensed product. Cloned locally at `~/workspace/github/enatega/food-delivery-multivendor` (4,213 files). |
| FoodOrdering-App | https://github.com/VijayMakkad/FoodOrdering-App | Supabase food-ordering app listed in the space. |

## Rideshare

| Project | Repo | What it is |
|---|---|---|
| Openfront Rideshare | https://docs.openship.org/docs/openfront/rideshare | Self-hostable open-source Uber alternative — ride booking, dispatch, trip lifecycle, safety, support and payments. The space links to its docs; no GitHub repo link is shown in the space itself. |
| LibreTaxi | https://github.com/ro31337/libretaxi | Free and open-source ridesharing. |
| Uber Clone (Expo / React Native) | https://github.com/qbentil/uber-clone | Uber clone in React Native / Expo. |
| Uber Clone ReactNative | https://github.com/muddasir03/Uber-Clone-ReactNative | Uber clone in React Native. |

## UPI payments (₹2,000 UPI Lite limit)

| Project | Repo | What it is |
|---|---|---|
| Mohur | https://github.com/ashusoni-eng/mohur | Open-source UPI payments. |
| YouPI-PG | https://github.com/youpi-pg/YouPI-PG | Self-hosted Node.js UPI gateway with dynamic QR, JS checkout and WhatsApp OTP, 0% platform fee. Its README labels it experimental / research only. |
| UPI Gateway | https://github.com/mynkdev-21/upi-gateway | Laravel 12 UPI gateway, MIT, multi-merchant with dynamic QR, auto-verification and signed webhooks. |
| AuraPay | https://github.com/monu564100/automated-payment-gateway | Node P2P UPI gateway with dynamic QR and bank-alert verification, 0% fee. Listed in the space as "UPI Gateway + AuraPay". |

## Offline / Bluetooth mesh

| Project | Repo | What it is |
|---|---|---|
| Bitchat | https://github.com/permissionlesstech/bitchat | Bluetooth mesh messaging (Jack Dorsey's Bitchat): no servers, SIM or internet, phones relay messages. Used in the space as the offline fallback for ride requests when the network drops. Whitepaper: https://github.com/permissionlesstech/bitchat/blob/main/WHITEPAPER.md |
| Bitchat Android | https://github.com/permissionlesstech/bitchat-android | Android version of Bitchat. |

## Notes

- Collecting customer money on behalf of vendors/drivers normally needs an
  RBI Payment Aggregator licence. The space also documents the direct-pay
  model: the customer pays the vendor directly on the vendor's own UPI ID/QR,
  and the vendor separately pays the platform a SaaS/listing fee. That is
  general information, not legal advice — check the exact flow with a
  lawyer/CA before launch.
- UPI Lite / payment limits change over time. Check current NPCI/RBI/bank
  limits before relying on the ₹2,000 figure for a launch.
