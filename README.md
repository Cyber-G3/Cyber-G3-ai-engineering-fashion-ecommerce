# Maison Élan Paris — Fashion Ecommerce Prototype

A responsive educational prototype built exclusively with **semantic HTML5 and Tailwind CSS (CDN)**. No React, Vue, backend, payment processing, or JavaScript application logic.

## Pages

- `index.html`: hero, new arrivals, best sellers
- `catalog.html`: 20 products in a responsive grid, category and size selectors (visual only)
- `product.html`: featured product, reference, size, quantity, descriptive copy
- `cart.html`: 3 representative items, line totals, subtotal, illustrative 20% tax and total
- `checkout.html`: three-stage visual form; payment fields disabled; no data submission
- `about.html`, `terms.html`, `privacy.html`: footer destinations

**Important:** Sample products, brand identity, addresses and pricing are fictional. Do not enter real personal or financial data. Prototype filters and cart controls do not persist data.

## Local preview

From the repository root run `npx http-server . -p 3000 -a 0.0.0.0`, then open http://localhost:3000.

## Collaboration

Work on feature branches; open pull requests to `main` for review rather than committing feature work directly to the default branch. Each PR should describe files and testing.

## Evaluation and delivery

Test links and responsive viewports (375px, 768px, 1440px), accessibility, broken images, and Lighthouse on a **public** deployment. Record an authentic screenshot from PageSpeed Insights or Lighthouse (target performance >= 80) as `pagespeed-result.png` before submitting. A public deployment has not yet been verified.
