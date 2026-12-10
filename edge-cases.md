# Edge cases and risk register

What can go wrong on Avievie, and on any high-end fashion store like it.

- **Part A** lists real defects I found by testing this site.
- **Part B** is a full catalogue of edge cases with the result of each test.
- **Part C** covers risks that appear once you add payments, stock and a backend, which this site does not have yet.
- **Part D** is a pre-launch checklist.

**How I tested.** Headless Chromium on `index.html`, desktop (1280px) and phone (375px touch), plus 320px, 280px and 2560px. Nothing was tested on real phones, in Safari or Firefox, or with a screen reader.

**Labels**
- **Tested**: I ran it and saw the result.
- **By design**: follows from how the site is built; not run separately.
- **Not tested**: could go wrong, but I did not try.
- **Severity**: Blocker (do not launch), High, Medium, Low.

---

## Part A. Defects found in this site

Ranked by how much damage they do to a customer or to the business.

**Fix status (2026-12-10).** A4 to A9, A11, A12 and the case-sensitivity note in A14 are fixed and re-tested (30 checks pass). A1, A2, A3, A10, A13 and the photo and colour notes in A14 need your data or a decision, or a backend, so they are open. The "Tested" results in Part B were recorded before the fixes; the rows affected are marked "fixed".

### A1. Placeholder text is visible to customers (Blocker, Tested)
Product pages show `Model is wearing size [SIZE] and is [HEIGHT] tall`, `[N]-day easy returns`, `Fabric: [FABRIC]`, `Care: [CARE INSTRUCTIONS]`. The size guide shows `[cm] / [in]`. The footer shows `GSTIN [NUMBER]`.
- **Why it matters:** for a luxury label, brackets in the copy read as an unfinished or untrustworthy shop. A missing return period and missing fabric details are also what buyers check before paying a premium.
- **Fix:** supply the real values, or remove each line until you have them.

### A2. Orders exist only in the customer's browser (Blocker, By design)
Placing an order builds a WhatsApp message and keeps the order in `sessionStorage`. Nothing is sent to you. The WhatsApp number is not set, so the button only shows a message.
- **What goes wrong:** the customer closes the tab, WhatsApp does not open, or they never press send. You never hear about the order, and they believe they ordered.
- **Also:** the order number is generated in the browser, so two orders could in theory share one, and nothing records it.
- **Fix:** add a backend or form service so every order is stored on your side first, then notify the customer.

### A3. Terms, Privacy, Shipping and Returns are not real pages (Blocker for collecting data, Tested)
Terms, Privacy, Journal, Read our story and Instagram show a "opens with the shop" message. The checkout collects name, phone, email and address.
- **Why it matters:** collecting personal data without a privacy notice and stated returns terms is a legal and trust risk. Check the exact requirements for India (for example the DPDP Act 2023 and the Consumer Protection (E-Commerce) Rules 2020) with a lawyer.

### A4. Malformed link breaks routing (Medium, Tested) **FIXED**
Opening `index.html#%E0%A4%A` throws `URI malformed` and the page does not update. Pasted or mangled links, chat apps and some scrapers produce such URLs.
- **Fix:** wrap `decodeURIComponent` in try/catch and fall back to home.
- **Done:** a bad link now opens the home page with no error.

### A5. Nothing limits quantity or checks stored data (Medium, Tested) **FIXED**
- You can press "+" past 150 and reach a bag total of ₹6,79,349.
- Edited storage is trusted: a quantity of `1.5` and `1000000000` and a size `ZZ` were all accepted, giving a total of ₹24,99,00,00,04,498.50.
- **Why it matters:** a typo or a bored visitor can build an absurd order. Once real payment exists, prices must be calculated on the server, never taken from the browser.
- **Fix:** whole numbers only, a cap (for example 1 to 5 per piece, lower for limited runs), and drop sizes the product does not offer.
- **Done:** a cap of 5 per piece (`CFG.MAX_QTY` in the config block), and saved bags are cleaned on load: whole numbers only, unknown sizes and products dropped. Server-side price checks are still needed once payment exists.

### A6. Two tabs overwrite each other's bag (Medium, Tested) **FIXED**
Tab A and tab B open on the same site. Adding an item in B does not appear in A (count stays 0, even after opening the bag). When each of two tabs added a different piece, a reload showed only one piece.
- **Fix:** listen for the `storage` event and re-read the bag before every write.
- **Done:** the bag and the wishlist update in every open tab.

### A7. Keyboard focus escapes the bag and filter panels (Medium, Tested) **FIXED**
The panels are marked as modal, but pressing Tab moves focus to the page behind after the first stop. The bag and the filters can also be open at the same time.
- **Why it matters:** keyboard and screen-reader users lose their place. It is also an accessibility compliance gap.
- **Fix:** trap focus inside the open panel, make the rest of the page inert, and allow one panel at a time.
- **Done:** Tab and Shift+Tab stay inside the open panel, and opening one closes the other. The rest of the page is not marked inert, so a screen reader can still reach it; a screen-reader test is still needed.

### A8. Browser Back leaves a panel open (Low to Medium, Tested) **FIXED**
With the bag or the size sheet open, pressing Back changes the page underneath but the panel stays open and the page stays scroll-locked.
- **Fix:** close the bag and size sheet in the route handler (the search bar and filters already close).
- **Done:** Back closes both and unlocks scrolling.

### A9. Checkout is looser than the product page (Low, Tested) **FIXED**
- PIN `000000` is accepted at checkout, but the product page's delivery check rejects PINs starting with 0.
- No maximum length: a 500-character name and a name containing HTML both pass (they are shown as plain text, so no script runs, but a very long order message may not fit in a WhatsApp link).
- Phone `+91 98765 43210` and an email with spaces are accepted (tidied before use).
- **Fix:** share one PIN rule, add length limits.
- **Done:** PINs starting with 0 are rejected at checkout, and fields have limits (name 80, address 120, city 50, email 100, phone 16).

### A10. Search engines and link previews see one page (High for a shop, By design)
Pages are `#product-...` hash routes on one HTML file. Search engines treat all of them as the home page, so no product can rank. Social and chat previews always show the home page. Other gaps: the `og:image` path is relative (previews need a full URL), and there is no canonical link, sitemap, robots file or product structured data. With JavaScript off, the shop and nav menus are empty and only the static home sections show.
- **Fix:** real URLs per product (static pages generated at build time, or a platform such as Shopify), plus structured data.

### A11. Small tap targets on phones (Low, Tested) **FIXED**
The header wishlist heart is 23px wide. Footer links are about 22px tall. Everything else on the shop page met a 40px target.
- **Done:** the heart is 44px wide and footer links are 44px tall on phones and touch screens.

### A12. Very small screens (Low, Tested) **FIXED**
No sideways scroll at 320px. At 280px every page is about 18px too wide.
- **Done:** the footer now stacks to one column on narrow screens. No sideways scroll at 280, 320 or 360px on home, shop, product, wishlist and checkout.

### A13. Business rule to decide: coupon removes free shipping (Low, Tested)
A ₹4,999 piece ships free. With `WELCOME10` the discounted amount (₹4,499) is below the ₹4,999 threshold, so ₹149 shipping appears: total ₹4,648 instead of ₹4,999. Pick whether the threshold applies before or after discounts, and say so on the page.

### A14. Smaller notes (Low, Tested)
- ~~Links were case-sensitive.~~ Fixed: `#SHOP` and `#Product-RED-SATIN-...` now work.
- Photos 2 to 4 of each product are crops of one photo. Premium buyers expect separate detail shots (fabric, back, close-up), and the label "photo 2 of 4" suggests they are.
- Colour filter groups are guessed from product names.
- Bag, wishlist and recent items live in the browser. Browsers can clear this storage, and Safari may clear it for sites not visited for about a week. Customers lose their bag.

---

## Part B. Edge-case catalogue

### B1. Routing and links
| Case | Result | Status |
|---|---|---|
| `#product-<unknown>` | Goes to `#shop` | Tested |
| `#product-` (empty) | Goes to `#shop` | Tested |
| `#shop-women-<unknown type>`, `#shop-women-dresses-extra` | Women list, unfiltered | Tested |
| `#shop-men-dresses` (type the category does not have) | Men list, 5 pieces; the filter is dropped | Tested |
| `#SHOP`, `#product-UPPERCASE` | Work (fixed) | Tested |
| Malformed `%` escape in the link | Opens home, no error (fixed) | Tested |
| `#checkout` with empty bag | "Your bag is empty", no form | Tested |
| `#order` with no order in this tab | "No order yet" and a link to the shop | Tested |
| Reload on `#order` | Order is still shown (same tab) | Tested |
| Open an order link in another tab | Order is not there (tab storage only) | By design |
| Back and forward through shop, product, checkout | Works; filters kept in the session | Tested |

### B2. Bag
| Case | Result | Status |
|---|---|---|
| Add without choosing a size | Message and focus to sizes | Tested |
| Same piece and size three times | One line, quantity 3 | Tested |
| Same piece, two sizes | Two lines | By design |
| Reduce quantity to 0 | Line removed, empty-bag message | Tested |
| Press Escape with the bag open | Closes | Tested |
| Corrupt bag data in storage | Ignored, empty bag, no crash | Tested |
| Bag holds a product that no longer exists | Dropped | Tested |
| Quantity above 5 | Stopped with a message (fixed) | Tested |
| Fractional or huge quantity, unknown size in storage | Cleaned on load (fixed) | Tested |
| Two tabs | Stay in sync (fixed) | Tested |
| Storage blocked (private window) | Reads and writes are wrapped in try/catch; works for the visit only | By design |
| Price changes after an item is in the bag | Bag always uses current prices; the customer sees the new total | By design |

### B3. Coupons and totals
| Case | Result | Status |
|---|---|---|
| Valid code, any letter case | Applied | Tested |
| Code below its minimum (`FESTIVE15`, ₹7,999) | "needs ₹7,999 in your bag. Add ₹3,500 more." | Tested |
| Bag later drops under the minimum | Coupon removed with a message | Tested |
| Unknown code | "That code is not valid." | Tested |
| Empty or blank code | "Enter a coupon code." | Tested |
| Two coupons | Only one at a time | By design |
| Free shipping exactly at ₹4,999 | Free | Tested |
| 10% off ₹5,998 | ₹600 (rounded to the rupee), total ₹5,398 | Tested |
| Rounding of paise | Whole rupees only; GST invoice rounding is not handled | By design |
| Coupon reuse, expiry dates, one-per-customer | Not possible without a backend (C4) | Gap |

### B4. Checkout and order
| Case | Result | Status |
|---|---|---|
| Empty form | 7 field errors, stays on checkout | Tested |
| Email `a@b` | Rejected | Tested |
| Phone with 9 digits, letters, or `0000000000` | Rejected | Tested |
| Phone with `+91` and spaces | Accepted | Tested |
| PIN with 5 digits | Rejected | Tested |
| PIN `000000` or starting with 0 | Rejected (fixed) | Tested |
| Name with 1 character | Rejected | Tested |
| Name in Devanagari | Accepted | Tested |
| Name with `<b>` tags, quotes, `&`, `₹` | Kept as typed in the message; no HTML is run | Tested |
| Address of only spaces | Rejected | Tested |
| Name of 500 characters | Limited to 80 (fixed) | Tested |
| Submit twice quickly | The form is replaced after the first submit, so a second order cannot be sent | Tested |
| State list | 34 entries plus the "Select" prompt | Tested |
| Payment methods | Radio buttons only; no payment is taken | Gap |

### B5. Search, filters and sort
| Case | Result | Status |
|---|---|---|
| `men` | Does not match "women" | Tested |
| Special characters `( [ \ * +?` | No error | Tested |
| `<img src=x onerror=1>` | Shown as text; no script runs | Tested |
| 400 characters, emoji, `₹`, accents | No error | Tested |
| No results | Message and popular suggestions | Tested |
| Enter after filters were set | Filters cleared so results are not hidden | Tested |
| Suggestions when the box is empty | Recent and popular terms | Tested |
| Filter, open a product, go back | Filters kept | Tested |
| Switch Women to Men with filters on | Filters reset | By design |
| Several filters leave 0 pieces | Message with "clear everything" | By design |
| Misspellings (`dres`) | Prefix match works; no fuzzy match (`dresss` finds nothing) | By design |

### B6. Product page, wishlist, recent
| Case | Result | Status |
|---|---|---|
| Photo gallery on touch devices | Swipe carousel and full-screen view replace hover zoom | Tested |
| Arrow keys and Escape in the full-screen view | Work, no errors | Tested |
| PIN check with `12ab` | "Enter a valid 6-digit PIN code." | Tested |
| PIN check with a valid PIN | Says no live delivery data yet | Tested |
| Wishlist holds a removed product | Dropped | Tested |
| Wishlist across reloads | Kept | Tested |
| Product with one size or no size | Not tested (every sample piece has several sizes) | Not tested |
| Sold-out size or product | No such state exists (C2) | Gap |

### B7. Layout, devices and settings
| Case | Result | Status |
|---|---|---|
| Sideways scroll at 320px (home, shop, product, wishlist, bag) | None | Tested |
| Sideways scroll at 280px | None after the fix | Tested |
| 2560px wide screen | Content stops at 1520px, 4 columns | Tested |
| 200% root text size | No sideways scroll | Tested |
| Very long product name on a phone | Wraps, no overflow | Tested |
| Photos fail to load | Space is reserved so the layout does not jump; alt text shows | Tested |
| Logo fails to load | Empty box in the header | Tested |
| Google Fonts blocked | Falls back to system serif and sans; layout holds | Tested |
| JavaScript off | Home sections only; no shop, menus or bag (A10) | Tested |
| Dark mode | Site stays light by design | Tested |
| Reduced-motion setting | Motion is switched off by a CSS rule | By design |
| Landscape phone, tablet in landscape, foldables | Not tested | Not tested |
| Safari (iOS and Mac), Firefox, Samsung Internet | Not tested | Not tested |
| Slow network, offline | Not tested; no offline mode | Not tested |

### B8. Accessibility checks that passed
| Check | Result |
|---|---|
| Text contrast: body 8.0:1, rust 5.0:1, grey 4.9:1, cream on green 10.4:1 | All pass 4.5:1 |
| Repeated IDs | None |
| Images without alt text | None |
| Buttons and links without a name | None |
| Form fields without a label | None |
| One main heading per view | Yes (shop view) |
| Focus trap in panels | Passes after the fix (A7); screen readers not tested |
| Screen reader reading order | Not tested |

### B9. Performance snapshot
- Page: 99 KB. Images: 4.6 MB across all product photos; the largest single photo is 89 KB.
- Cards load 480px thumbnails (about 30 KB each) instead of full photos.
- Not measured: load time on 3G, layout shift score, time to first photo.

---

## Part C. What can go wrong once this is a real luxury store

This site is a front end with sample data. The items below do not exist yet, but each one is where premium shops usually get hurt.

### C1. Trust and brand
- **Photos that do not match the product.** Colour that looks different on delivery is the top return reason in fashion. Photograph in daylight, show real detail shots, and state the fabric.
- **Fake or thin reviews.** Do not show reviews you cannot verify; invented ones can breach consumer law.
- **Wrong size advice.** Sizes differ per cut. Publish measured garment charts, say what size the model wears, and show height.
- **Prices that change by page.** One source of truth for prices; the bag, checkout and invoice must always agree.
- **Tone mistakes.** Countdown timers, "only 2 left" banners and heavy discounts weaken a premium brand. Use scarcity only when it is true.

### C2. Stock and limited runs
- **Overselling.** Two customers buy the last piece at once. Needs stock held and counted on the server.
- **Per-size stock.** A shirt can be sold out in M but not L. The size buttons need a sold-out state and a way to be told when it is back.
- **Made-to-order lead times.** Small-run pieces can take weeks; show the date before payment, not after.
- **Holding stock in the bag.** Decide whether the bag reserves a piece, and for how long.

### C3. Payments
- **Payment taken but order not saved** (browser closes before the confirmation page). Needs a server-side confirmation from the payment provider.
- **Order saved but payment failed**, and **double charges** from pressing Pay twice or from a retry.
- **UPI and card timeouts**, bank redirects that never return, and customers who pay twice.
- **Cash on delivery** (popular in India): higher refusal and return-to-origin rates, and fake orders. Common controls are an OTP or phone check, a small COD fee, limiting COD by PIN or order value, and blocking repeat refusers.
- **Prices tampered in the browser.** Always recalculate price, discount, tax and shipping on the server.
- **Card data.** Never handle card numbers yourself; use the provider's hosted form.

### C4. Coupons and promotions
- **Codes shared on coupon sites**, stacked with sale prices, or used by one person many times. Needs limits per customer, expiry, and clear stacking rules.
- **Discounts on already-discounted items**, and refunds that return the full price instead of what was paid.

### C5. Shipping and logistics
- **PIN codes your courier does not serve**, or serves with a surcharge. Right now the PIN check only checks the format.
- **Delivery estimates that are too optimistic.** Under-promise.
- **Damaged or lost parcels.** Packaging for delicate fabrics, insurance, and a process for claims.
- **Wrong addresses and missing landmarks**, causing failed deliveries. Ask for a landmark and confirm by phone for high-value orders.
- **Heavy items and embroidered pieces** (like the lehenga) need dimensions and weight for correct charges.

### C6. Returns, exchanges and refunds
- **A return policy that is vague or hidden.** State the period, condition (tags, wear), who pays shipping, and how long refunds take.
- **Wardrobing** (wear once, return) and **return of altered or washed pieces.** Needs inspection rules.
- **Refund to the original method vs store credit**, and refunds for cash-on-delivery orders (needs bank details).
- **Exchanges for out-of-stock sizes.**

### C7. Tax, pricing and legal (check with an accountant or lawyer)
- **GST:** invoice with GSTIN, correct rate for the garment price band, and tax shown as the law requires. Prices here are "inclusive of taxes" in the text, which must match your actual invoices.
- **Maximum retail price and label rules** for garments, and country-of-origin and seller details on the page.
- **Consumer rules for online sellers in India**, including a grievance contact, cancellation terms and the information shown before purchase.
- **Data protection:** consent, a privacy notice, how long you keep data, and how customers ask for deletion.
- **Sending customer details over WhatsApp** is not private from the customer's side and puts their address in a chat history; be clear about it.

### C8. Security and privacy
- **Spam orders and bot sign-ups.** Needs rate limits and a captcha on forms.
- **Stolen cards and fraud.** Use the payment provider's risk checks.
- **Admin access.** Strong passwords, two-step login and limited staff permissions.
- **Third-party scripts** (chat widgets, analytics) can leak data or slow the site; add only what you need.
- **Account takeover** once customer accounts exist.
- **Newsletter form** currently sends nowhere. A real one needs consent and an unsubscribe link.

### C9. Discoverability and marketing
- **Not ranking** because of hash routes (A10).
- **Broken social previews** from relative image paths and no per-product tags.
- **Tracking:** nothing measures visits, abandoned bags or conversion. Add analytics with a consent banner where required.
- **Abandoned-bag emails** need a captured email and consent.
- **Instagram and WhatsApp links** that lead nowhere damage trust.

### C10. Operations and content
- **Only you can update products.** Prices and photos are in the code. A non-technical owner needs a content admin.
- **Wrong or stale information after a change.** Keep one product list, and test after each update.
- **Customer service load:** where do "where is my order?" questions go? Needs an order-status page or messages.
- **Seasonal peaks** (festive season, sales): the site and courier both need capacity.

### C11. Hosting limits
- **GitHub Pages is static.** No server code, no order storage, no payment confirmation, and no custom response headers (for security headers) or redirects.
- **Custom domain and HTTPS** need setup; a missing domain makes the site look temporary.
- **A single point of failure.** If the repository or Pages setting changes, the site disappears.
- **Pages publishing delay** after each push (usually minutes).

---

## Part D. Pre-launch checklist

**Blockers**
- [ ] Replace every `[...]` placeholder (A1)
- [ ] Real Terms, Privacy, Shipping and Returns pages (A3)
- [ ] Orders saved on your side, not only in the customer's browser (A2)
- [ ] Real prices, sizes, fabric, care text, return period, GSTIN
- [ ] Set the WhatsApp number or remove the button

**Before real traffic**
- [x] Quantity cap and stored-data checks (A5)
- [x] Focus trap and one panel at a time (A7), Back button fix (A8)
- [x] Bag sync between tabs (A6), malformed-link guard (A4)
- [ ] Real URLs per product and complete share tags (A10)
- [ ] Real detail photos for each piece
- [ ] Test on iPhone Safari, Android Chrome, one low-end phone
- [ ] Test with a screen reader (VoiceOver or TalkBack)
- [ ] Decide the coupon and free-shipping rule (A13)

**When adding payments and stock**
- [ ] Server-side price, tax, discount and stock checks
- [ ] Payment confirmation handled by the provider, not the browser
- [ ] Out-of-stock states and back-in-stock requests
- [ ] COD controls and returns process written down
- [ ] Order status messages to customers

The code fixes (A4 to A9, A11, A12) are done. What is left needs your content, a decision, or a backend.
