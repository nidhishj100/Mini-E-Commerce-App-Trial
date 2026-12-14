# Desk Bazaar: Mini E-Commerce App

Project 05, Fullstack Web Development (InternCircle).
A practice online shop with a working cart, totals and a demo checkout. **No real payments and no card details.**

**Live app:** `https://YOUR-USERNAME.github.io/desk-bazaar/`

## Option chosen
I chose the **shop with a shopping cart** option.

## Features
- 10 made-up products rendered from a JavaScript array (id, name, price, category)
- Category filter, search and price sorting
- `addToCart`, `changeQuantity`, `removeItem` using a cart object keyed by product id
- Cart table with quantity buttons, line totals, grand total and an empty-cart message
- Checkout preview in a `<dialog>`, clearly labelled as a demonstration
- Cart and coupon saved in `localStorage` (survive reload; bad data is ignored)
- Responsive: the cart becomes a slide-up panel on phones

## How totals are calculated
1. Prices are stored as numbers and formatted only for display with `toLocaleString('en-IN', { style: 'currency', currency: 'INR' })`.
2. **Subtotal** = `reduce` over the cart, adding `price × quantity` for each item (products found by id).
3. **Discount** = 10% of the subtotal if the coupon `STUDENT10` is applied.
4. **Delivery** = ₹40 if the subtotal is above 0 and below ₹500, otherwise free.
5. **Total** = subtotal − discount + delivery.

## Files
| File | Purpose |
|---|---|
| `index.html` | Page structure and the checkout `<dialog>` |
| `style.css` | Layout, colours and responsive rules |
| `script.js` | Data, cart logic, totals and rendering |

## Run locally
Open the folder in VS Code and start **Live Server** on `index.html`.

## Publish on GitHub Pages
1. Create a repository and upload `index.html`, `style.css`, `script.js`, `README.md`.
2. Go to **Settings > Pages**, choose branch `main`, folder `/ (root)`, then Save.
