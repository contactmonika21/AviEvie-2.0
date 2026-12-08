# Avievie.com: Website Audit & Redesign Plan

Dec 8, 2026 · Live version: https://claude.ai/artifact/MjwqJiVhDkdmxYZtRGkbFR

## Summary

Avievie.com has real products and a good founder story, but it reads as unfinished. That costs trust and sales. The store runs on Wix with 72 products (women's dresses and co-ords, men's formal shirts, vest coats). Several public pages still have Wix template text, the policies contradict each other, and SEO titles are broken on every category page. Most of this can be fixed in a week inside Wix, before any redesign.

**Top 5 fixes, in order:**

1. Replace the template text on Store Policy ("I'm a customer care section...") and the All Products category description ("This is your category description..."). Fill in or hide the empty FAQ page.
2. Make one consistent policy: returns are 14 days on one page and 7 days on another, and refunds take "3 days" or "3–7" or "7–10" days depending on where you look. Use one email (info@avievie.com or the Gmail address, not both).
3. Fix the SEO title template. Category titles read "Men's CollectionWomen fashion wear | Avievieavievie.com", with words run together and women's text on the men's page.
4. Fix the pricing story. Almost everything is "75–80% off" all the time (₹4,999 → ₹999). A permanent sale on everything makes the regular price look fake and undercuts the "luxe" positioning.
5. Add what Indian shoppers check before buying: delivery time, shipping cost, COD availability, fabric and care, and a WhatsApp button on every product page.

## High priority: trust and sales blockers

These are the issues a first-time visitor or Google will notice. Fix them first.

| Area | Issue found | Fix |
| --- | --- | --- |
| Content | [Store Policy](https://www.avievie.com/store-policy) is unedited Wix template: "I'm a customer care section", "Click here to add your own text and edit me". | Write real shipping, payment and privacy sections, or unpublish the page and remove its footer link. |
| Content | [All Products](https://www.avievie.com/category/all-products) shows "This is your category description. It's a great place to tell customers..." | Write 2–3 lines about the collection, or delete the description. |
| Content | [FAQ](https://www.avievie.com/faq) says "No FAQs yet" but is linked in the footer. | Add 8–10 real answers (delivery time, COD, sizes, returns, fabric care) or remove the link. |
| Policy | Returns: 14 days on the [Return & Refund page](https://www.avievie.com/return-refund-policy), 7 days in [Terms](https://www.avievie.com/terms-and-conditions). Refund timing is stated three different ways. "Return shipping" heading has no text. | One policy, one number. State who pays return shipping. Link to it from every product page. |
| Policy | The "returns portal" link goes to the homepage. | Link to a real return request form, or to WhatsApp/email with clear steps. |
| Trust | Two support emails (info@avievie.com and a Gmail address). No business entity name or GSTIN shown. | Use the domain email everywhere. Show legal name and GSTIN in the footer; Indian buyers look for these. |
| Pricing | Nearly every product is shown at 75–80% off (₹4,999 → ₹999; ₹3,999 → ₹700). | Price honestly: one real price plus occasional, time-limited sales. A permanent 80% off reads as "fake MRP" and fights the luxe brand. |
| SEO | Category page titles are broken: "Men's CollectionWomen fashion wear \| Avievieavievie.com". The men's page also carries a women's-wear social description. | In Wix SEO settings for category pages, use "{Category} \| Avievie" and write a description per category. |
| SEO | Homepage title is "Avievie \| Luxedresses", and the H1 is "CASUAL MADE CLASSY upto 80% OFF". A search for "avievie" did not return the site in my test. | Title like "Avievie – Premium Women's Dresses & Men's Formal Shirts \| Made in India". Submit the sitemap in Google Search Console and check the brand query there. |
| Product page | No delivery time, shipping cost, COD info, fabric, fit or care details. No reviews yet. | Add a short spec block (fabric, fit, care, model size), a delivery/returns line under the price, and ask the first buyers for photo reviews. |

## Medium priority: polish, navigation and SEO depth

| Area | Issue found | Fix |
| --- | --- | --- |
| Brand | The name is spelled Avievie, AviEvie, AVIEVIE, AvieEvie and "AviEie's" across products, blog titles and pages. | Pick one spelling (suggest "Avievie" in text, logo as designed) and bulk-edit product names. |
| Product names | Every name starts with "AviEvie's ...", so titles get cut off in grids ("...Crop Top & Maxi Skir"). Two products share the name "Off-White Woollen Co-ord Set" at different prices. "Woolen" and "Woollen" both used. | Drop the brand prefix. Name by colour + item + detail ("Black & Gold Woollen Co-ord Set"). Make every name unique. |
| Navigation | Menu "WOMEN" and "MEN" go to avievie.com/#women-collection (non-www anchor), which reloads the homepage instead of opening a category. Footer "Home" points to /home, an older noindexed copy of the homepage titled "LUXURY REDEFINED". | Point WOMEN/MEN at the real category pages. Delete or redirect /home. |
| Navigation | Filters exist (type, price, colour, size), but the 19 colour swatches have no text labels. No breadcrumbs on product pages. | Add colour names. Add breadcrumbs (Home › Women › Dresses). |
| Accessibility | Our Story images use file names as alt text ("3.jpeg", "6.jpeg") and a photographer credit. Product thumbnails all share one alt text. The [Accessibility](https://www.avievie.com/accessibility) page is one sentence. | Describe each image. State the standard you aim for (WCAG 2.1 AA) and how to report a problem. |
| Copy | Our Story heading has an unclosed quote: Be Among the First to "Carry yourself effortlessly. It also still says the brand is "launching soon". "upto" in the hero should be "up to". | Proofread every page. Remove pre-launch wording now that the shop is live. |
| SEO | No Product structured data (JSON-LD) was visible on product pages, only Open Graph tags. Meta descriptions are long brand blurbs repeated on every category. | Wix Stores normally outputs Product schema; check it in Google's Rich Results Test. Write unique 150-character descriptions. |
| Blog | 8 posts (Oct–Nov 2025), none since. Titles have grammar issues ("Floral Wear For Women's", "AvieEvie:"). | Fix titles. Post once or twice a month, each linking to 2–3 products. |
| Conversion | No WhatsApp chat, no first-order offer pop-up, and the newsletter box has text but no visible email field on some pages. | Add a WhatsApp button, a working email/phone capture, and an abandoned-cart message. |

## Low priority: small cleanups

- "Thanks for submitting!" form text sits in the markup of most pages. Check it isn't visible on mobile.
- The address has a stray space ("UP- 201009"), and phone numbers are written two ways (081-30211144 and 8130211144). Use +91 81302 11144.
- Two Razorpay badges appear in the footer. One is enough, next to UPI, card and COD icons.
- Copyright still says 2025.
- A product URL repeats a word ("men-men-midnight-blue..."). Fix the slug and keep a redirect from the old one.
- "Popular searches" in the footer lists Accessibility and Store Policy, which aren't searches. Rename it to "Shop" and keep only product links.
- The Terms page has the Privacy Policy heading twice. Give privacy its own page.

## Redesign direction

Recommended direction: **"Quiet luxury, made in India."** Lead with Ankit's story and craftsmanship, not discounts. The founder story on Our Story (sewing capes from old curtains, friends asking where his clothes came from) is the brand's best asset, and today it's hidden behind a sale banner.

**Look and feel**

- Warm neutral palette that matches the products: off-white background, deep chocolate brown, black, with a muted gold accent. Use red only for real sale tags.
- One elegant serif for headings and one clean sans-serif for text. Lots of white space, fewer words in capitals.
- Large, consistent product photography: same background, same crop, one on-model shot and one detail shot (fabric, French cuff) for every item.

**Homepage, top to bottom**

1. Hero: one strong on-model image, a short line ("Tailored in India. Made to be worn with confidence."), and two buttons: Shop Women, Shop Men.
2. Trust strip: free shipping threshold, COD available, easy returns (one clear window), secure payments.
3. Shop by category tiles: Dresses, Co-ords, Vest Coats, Formal Shirts, Ethnic.
4. Bestsellers (4–8 products), with real prices.
5. Founder story teaser with Ankit's photo and a link to Our Story.
6. Customer photos and reviews (Instagram feed once reviews exist).
7. Newsletter with a first-order code, then a simple footer.

**Product page**

- Gallery, name, price, size selector with an inline size guide, Add to Cart and Buy Now.
- Directly under the button: delivery estimate by pincode, COD, returns in one line, WhatsApp "Ask about this item".
- Tabs for Fabric & Care, Fit, Shipping & Returns. Reviews below, then "Complete the look".

**Navigation**

Women (Dresses, Co-ords, Tops & Skirts, Vest Coats, Ethnic) · Men (Formal Shirts, Trousers) · New In · Sale · Our Story. Footer: Help (Contact, Shipping, Returns, FAQ, Size Guide), Company (Our Story, Blog), Legal (Terms, Privacy).

**Platform**

Stay on Wix for now: all fixes above can be made there, and a rebuild won't fix content problems. If the catalogue and orders grow, Shopify has better Indian apps (COD, WhatsApp, Shiprocket, reviews). Decide that after the content and pricing are fixed.

**Suggested order of work**

1. Week 1: High priority fixes (template text, policies, titles, pricing, product details).
2. Week 2: Medium fixes (names, navigation, alt text, WhatsApp).
3. Weeks 3–4: Reshoot key products, then redesign the homepage and product template in the new style.

## How this audit was done

I read 14 pages of the live site on 8 Dec 2026: home, /home, Our Story, All Products, Casual Dresses, Men, a product page, Contact, FAQ, Blog, Store Policy, Accessibility, Return & Refund Policy, Terms, plus robots.txt and the sitemap. Nothing was submitted or contacted.

Limits: I read the page content and markup but could not open the site in a real browser, so I have not measured page speed or checked the mobile layout and visuals. Next step: run [PageSpeed Insights](https://pagespeed.web.dev/) on the homepage and one product page, and view the site on a phone. Wix sites often score low on mobile speed because of large images and scripts; compress hero images and limit apps and animations. One product page reading came from a cached copy from Sept 2026, which showed ₹1,249 where the listing now shows ₹999.
