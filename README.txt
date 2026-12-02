# Chetana General Store website starter

This is a responsive bilingual (English/Nepali) website starter for Chetana General Store, Gaighat, Udayapur, Nepal.

## Preview
Open `index.html` in a web browser.

## Before publishing
1. Open `index.html` in a text editor.
2. In the script near the bottom, set `STORE_WHATSAPP` to your WhatsApp number with Nepal country code `977` and digits only (no `+`, spaces or dashes).
3. Set `STORE_PHONE`.
4. Replace the sample products and prices in the `products` array. Prices are currently set to `0` so the site does not invent prices.
5. Replace the address, opening hours and map placeholder in the Contact section.
6. Test on a phone and desktop.

## Current functionality
- Responsive home, products, about and contact sections
- English / Nepali language toggle
- Product search and category filters
- Shopping basket with quantities
- Demo checkout that prepares a WhatsApp order
- Contact form that prepares a WhatsApp message

## Important limitations
- This is a front-end starter, not yet a live hosted website.
- Online payments are not connected.
- Orders are not stored in a database and stock is not tracked.
- The checkout only opens WhatsApp after you add the store WhatsApp number.
- Add real product photos, prices, contact details and a verified map link before publishing.
- For online payments in Nepal, integrate a supported payment provider (for example, a merchant account with eSewa or Khalti) after the business account and merchant credentials are ready. Never put secret API keys in front-end code.
