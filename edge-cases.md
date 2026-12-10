# Edge cases

Checked with headless Chromium against `index.html` (desktop 1280px unless noted).
**Tested** = I ran it and saw the result. **By design** = follows from how the site is built, not exercised separately. **Gap** = known limitation.

## Routing and URLs
| Case | Result | Status |
|---|---|---|
| `#product-<unknown slug>` | Redirects to `#shop` | Tested |
| `#shop-women-<unknown type>` | Shows the Women list unfiltered (10 pieces) | Tested |
| `#anything-else` | Shows the home page | Tested |
| `#checkout` with an empty bag | "Your bag is empty" message, no form | Tested |
| `#order` with no order in this tab | "No order yet" with a link to the shop | Tested |
| Reload on a product or shop URL | Works; the site is static with hash routes | By design |

## Bag and coupons
| Case | Result | Status |
|---|---|---|
| Add to bag without a size | "Select a size to add this to your bag." and focus moves to the sizes | Tested |
| Same piece and size added 3 times | One line, quantity 3 (bag count 3) | Tested |
| Quantity decreased to 0 | Line removed; bag shows the empty message | Tested |
| Escape with the bag open | Closes the bag | Tested |
| Corrupt bag JSON in localStorage | Ignored; bag starts empty, no crash | Tested |
| Bag holds a product that no longer exists | Dropped on load; count is 0 | Tested |
| Coupon below its minimum (`FESTIVE15`) | "needs ₹7,999 in your bag. Add ₹3,500 more." | Tested |
| Unknown coupon | "That code is not valid." | Tested |
| Empty or blank coupon | "Enter a coupon code." | Tested |
| Lowercase coupon (`welcome10`) | Accepted | Tested |
| Coupon applied, then bag changes | Discount recalculated; coupon message cleared | By design |
| Free shipping at or over ₹4,999 | Shipping line is free; below it, ₹149 | By design |

## Checkout
| Case | Result | Status |
|---|---|---|
| Submit the empty form | 7 field errors shown, stays on `#checkout` | Tested |
| Address like "12 Main Road" | Accepted (short-address bug fixed in Phase 1) | Tested |
| Placing an order | Builds a WhatsApp message; nothing is sent to a server | By design |
| WhatsApp number not set | Button shows a toast instead of opening a chat | By design |
| Payment | None. No card, UPI or COD processing exists | Gap |
| Inventory | No stock limits; any size can be added | Gap |

## Search and filters
| Case | Result | Status |
|---|---|---|
| Search `men` | Does not match "women" (word-prefix matching) | Tested |
| HTML in search (`<img src=x onerror=1>`) | Shown as plain text, no script runs, no page errors | Tested |
| Search with no matches | "Nothing matches" with popular suggestions | Tested |
| Search typed, Enter pressed while filters are active | Filters are cleared so results are not hidden | Tested |
| Filter then open a product and go back | Filters kept for the session | Tested |
| Switching Women to Men with filters on | Filters reset | By design |
| Colour filter | Groups are guessed from product names, so a name without a colour word falls under "Other" | Gap |

## Wishlist, recently viewed, PIN
| Case | Result | Status |
|---|---|---|
| Wishlist holds a product that was removed | Dropped on load (count 1 of 2 saved slugs) | Tested |
| Wishlist across reloads | Kept (localStorage, this browser only) | Tested |
| Private window or storage blocked | Reads and writes are wrapped in try/catch; features work for the visit only | By design |
| PIN `12ab` or fewer than 6 digits | "Enter a valid 6-digit PIN code." | Tested |
| PIN starting with 0 | Rejected | By design |
| Valid PIN | Says the PIN is noted and that there is no live delivery data | Tested |

## Mobile and touch
| Case | Result | Status |
|---|---|---|
| Hover-only features on touch | Second card photo, zoom-on-hover and dropdowns hover are off; carousel, lightbox and accordion menu replace them | Tested at 375px |
| Horizontal scroll at 360 and 375px | None on shop, product, checkout | Tested |
| Dropdown menus on tablets in landscape | Open on tap or focus | Not tested on a real device |

## Not covered
- Real devices, Safari and Firefox. Tests ran in Chromium only.
- Screen readers. Labels, roles and focus handling exist but were not tried with VoiceOver or NVDA.
- Slow or offline networks, and very large bags.
- The live GitHub Pages site, which I cannot open from my environment.
- Prices, coupons, sizes and descriptions are sample values until real data is supplied.
