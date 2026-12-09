# AVIÉVIE 2.0: Phase 1 source audit and UX report

Date: 9 December 2026
Scope: the storefront in `index.html` (single-page site with hash routes), `img/`, and the brand SVGs in `brand/`.

## How this was tested

- Every check below was run in headless Chromium against the local files, at 1440px desktop and at 360, 390 and 768px with touch emulation.
- "Works" means it was exercised and behaved correctly. Anything not exercised is listed under "Not tested".
- Not tested: the live GitHub Pages address (the test environment cannot reach it), real phones and real browsers other than Chromium, screen readers, Lighthouse scores.

## 1. Pages and components

| Route | What it is |
|---|---|
| `#top` (home) | Hero with two arched photos, trust strip, four featured products, maker story, three "fabric / finish / fit" blocks |
| `#shop`, `#shop-women`, `#shop-men`, `#shop-ethnic` | Collection page: category chips, type filter, sort, product count, grid |
| `#product-<slug>` | Product page (15 products): gallery, size buttons, size guide, accordions, related products |
| `#checkout` | Guest checkout form with order summary and coupon |
| `#order` | Order summary with WhatsApp and copy buttons |

Shared components: header with search bar, mobile menu, bag drawer (quantities, free-shipping bar, coupon, totals), size bottom sheet (Quick add), full-screen photo viewer, sticky mobile add-to-bag bar, size-guide and info dialogs, footer with newsletter form, toast messages.

## 2. Product data

- 15 products, all from the photos in `assets/photos` (10 women, 5 men; one of the women's items is the lehenga, tagged Ethnic). No skirts exist in the photo set, so none are shown.
- **Prices are sample values**, not real prices.
- Each product has one real photo. The other three product-page images are **close-up crops of that same photo**, not separate shots.
- There is no colour, variant, stock or availability data. Every size is treated as available.
- Product names for 11 items were derived from file names. Descriptions are short and based only on the name and photo.

## 3. What works (tested)

| Area | Result |
|---|---|
| Collection grid | 15 pieces shown; Women 10, Men 5, Ethnic 1 |
| Sorting | Low to high and high to low both correct |
| Type filter | Works; resets when the category changes |
| Search | "dress" 4, "shirt" 5, "co-ord" 3, "black" 3, "satin" 1, "lehenga" 1, "xyz" shows the no-results message |
| Product page | 4 photos, hover zoom on desktop, swipe gallery and full-screen zoom on touch, size required before adding |
| Bag | Add, change quantity, remove, survives a page reload (stored in the browser) |
| Coupons | WELCOME10 applies; FREESHIP applies; FESTIVE15 correctly refuses below ₹7,999; unknown codes show an error |
| Checkout | Empty form shows field errors; valid form reaches the order screen and clears the bag |
| Mobile | No sideways scrolling at 360, 390, 768 on home, shop, product, checkout (after the fix below) |
| Console | No JavaScript errors during any of the above |

## 4. Defects found and fixed in this phase

1. **Filters were lost when returning from a product page.** The type filter reset on Back. Fixed: it now stays unless the category changes.
2. **Search for "men" also matched "women"** (15 results instead of 5). Fixed: search now matches whole words.
3. **Checkout overflowed sideways at 360px.** Fixed.
4. **Small tap targets.** Text links and category chips were 18 to 39px tall. Fixed by enlarging the tappable area without changing the layout. Some inline form controls still measure under 40px (radio buttons inside larger labels).

## 5. Placeholders still in the site

`[N]`-day returns, `[SIZE]` and `[HEIGHT]` for the model, `[FABRIC]`, `[CARE INSTRUCTIONS]`, `GSTIN [NUMBER]`, size-guide measurements `[cm] / [in]`. The WhatsApp number is empty, so the "Chat with us on WhatsApp" link only shows a message.

Links that show "opens with the shop" instead of going anywhere: Journal (header and footer), Read our story, Instagram, Terms, Privacy.

## 6. Mock or local-only (must not be mistaken for production)

- **Prices, shipping fee, free-shipping threshold and coupon codes are sample values.** The coupon codes are readable in the page source, so real coupons must be validated on a server.
- **The cart is stored in the visitor's browser.** There is no account, no cross-device cart, no inventory check.
- **Checkout does not take payment or save orders.** It builds an order message that the customer sends on WhatsApp. "UPI, cards and netbanking" is shown as coming soon.
- **The newsletter form validates the email but does not send it anywhere.**

## 7. Missing compared with the brief

- Announcement bar, Shop Women / Shop Men entry points on the home page, New Arrivals, Bestsellers, curated edits, Shop the Look, editorial section, customer reviews.
- Header: New In, Collections, Account and Wishlist icons, mega-menus for Women and Men.
- Collection page: size, colour, price and availability filters; mobile filter drawer; wishlist; alternate image on hover.
- Product page: colour selection, PIN-code delivery checker, reviews, Complete the Look, genuine discount display, real model measurements, fabric, fit and care text.
- Search: predictive suggestions, recent and popular searches.
- Commerce: Shopify (or other) integration, variant inventory, real checkout and Indian payment methods, shipping calculation, accounts, returns and exchanges, order tracking.

## 8. Design differences from the brief

| Item | Brief | Current site |
|---|---|---|
| Palette | Ivory `#F5F1EA`, ink `#292722`, taupe `#81786D`, sand `#DDD1C0` | Forest green `#203a2e` with cream and rust |
| Headline font | Cormorant Garamond | Fraunces |
| Interface font | Inter | DM Sans |
| Logo | Approved AV + AVIÉVIE, dark on ivory and white on dark | Light version only, on green. The artwork is **sans-serif italic**, although the brief says "serif"; the supplied image was treated as the source of truth |
| Logo variants | Six variants including horizontal and one-colour | Stacked light version used; others exist in `brand/` but are not wired in |

## 9. Performance

- `index.html` is about 80 KB with CSS and JavaScript inline (nothing is cached separately).
- Home page images: hero 65 KB + 51 KB, maker photo 70 KB, plus four product images (about 58 KB each, loaded lazily).
- Collection page loads up to 15 product images, roughly 0.9 MB.
- All 60 product images total about 3.5 MB. They are 720px-wide JPEGs with no WebP and no responsive sizes.
- Fonts come from Google Fonts (external request).

## 10. Accessibility (quick pass)

- Every image has an `alt` attribute, every button on the product page has a name, page language is set, dialogs and the bag drawer can be closed with Escape, focus outlines are visible.
- Contrast: body text 8.0:1, rust prices 5.0:1, grey notes 4.9:1, cream on green 10.4:1 (all pass). **Form placeholder text is 3.9:1, below the 4.5:1 target.**
- No "skip to content" link.
- Not tested with a screen reader.

## 11. Recommended phases

1. **Phase 2, design system and brand:** switch to the ivory, ink, taupe and sand palette with Cormorant Garamond and Inter; shared tokens; logo variants wired in; fix placeholder contrast.
2. **Phase 3, homepage and navigation:** announcement bar, Women/Men entry points, New In, Collections, mega-menus, icons, new home section order.
3. **Phase 4, collection and product pages:** size, colour, price and availability filters with a mobile filter drawer, wishlist, alternate hover image, PIN-code checker, Complete the Look, reviews.
4. **Phase 5, cart and checkout:** Shopify architecture and real checkout. Needs a store, real prices, stock and payment provider.
5. **Phase 6 and 7:** mobile refinement, testing, image optimisation (WebP, responsive sizes).

Items that need real information from the brand before they can be finished: prices, stock, colours, fabric, care, model sizes, size charts, return policy, WhatsApp number, GSTIN, customer reviews.
