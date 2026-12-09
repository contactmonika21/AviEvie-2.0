# Phase 2: improvements on the existing design

Design unchanged (green and cream, Fraunces and DM Sans, logo). Only functionality was added.

## Added and tested (headless Chromium, desktop and 375px touch)
- Announcement bar (dismissible, text from config values; coupon is a sample code)
- Women and Men dropdowns with type links and counts (`#shop-women-dresses` style routes); mobile menu shows the same links
- Filters drawer: type, colour, price (multi-select), active filter pills, Clear all, remembered for the session
- Card heart and Wishlist page (saved on this device only), second photo on hover (hover devices only), 480px thumbnails via srcset
- Predictive search: product suggestions, recent searches, popular terms, no-result suggestions; Enter shows all results
- Product page: Save to wishlist, delivery PIN check (format check only, no live delivery data), Recently viewed
- Skip link, higher placeholder contrast

## Not built (needs real data or a backend)
Reviews, accounts, order tracking, stock or size filters, Complete the Look.

## Notes
- Colour groups are derived from product names. Prices and coupons remain sample values.
