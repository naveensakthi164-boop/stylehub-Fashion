# StyleHub — Fashion & Apparel (WD-EC-002)

A responsive frontend fashion e-commerce demo built with HTML5, CSS3 and vanilla JavaScript. It uses browser `localStorage` for a demo cart, wishlist, profile and order history. No database or real payment gateway is connected.

## Files
- `index.html` — page structure and sections
- `style.css` — responsive styling and layout
- `script.js` — product data, filters, product options, cart, checkout demo, wishlist and local storage

## Run locally
1. Download or clone this repository.
2. Open `index.html` in a browser. For a smoother development workflow, use VS Code with the Live Server extension.

## Deploy with GitHub Pages
1. Create a **public** GitHub repository (for example, `stylehub-fashion`).
2. Upload `index.html`, `style.css`, `script.js` and `README.md` to the repository root.
3. Open **Settings → Pages**.
4. Under Build and deployment, select **Deploy from a branch**, choose `main` and `/ (root)`, then Save.
5. Wait for GitHub Pages to publish and open the generated URL.

## Features
- Men, Women and Kids collections
- Product search, category, size, colour and price filters
- Product quick view with size selection
- Add to bag, quantity adjustment, remove item and automatic totals
- Shipping calculation and demo checkout
- Wishlist, demo profile and local order history
- Responsive mobile navigation and layouts

## Important demo note
This is a frontend academic project. Checkout does not process real payments, and profile/order information is stored only in the current browser using localStorage. Product photographs load from Unsplash and therefore require an internet connection.
