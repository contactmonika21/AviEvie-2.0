# Image brief for Avievie

Everything the site needs, with sizes, file names and prompts you can paste into Google Stitch (or Gemini / Imagen if Stitch only makes UI mockups and not plain photos).

## Read this first
- **Use real photos for product pages.** If an AI image shows a garment that differs from the one you ship (colour, fabric, cut, buttons), customers return it and it can count as a misleading listing. AI is safe for mood and campaign images (home page, banners, shares). For the 60 product images, AI is only a stand-in until you have photographed the actual pieces.
- The prompts below describe each piece from its name only. Add your real details (fabric, buttons, lining, length) before generating.
- Keep one model look across a product's four shots, and check hands, buttons, collars and cuffs before accepting any image.

## Style that matches the site
Deep forest green and cream, warm sandstone, quiet and modern. Brand colours: forest `#203a2e`, cream `#f3ebdf`, rust `#a24b2a`.

**Paste this at the start of every prompt (style block):**
> Editorial fashion photograph for an Indian luxury label. Soft natural window light, warm sandstone and cream backdrop, calm and minimal, 85mm lens, shallow depth of field, realistic fabric texture, natural skin, natural hands, no text, no logos, no watermark. Portrait 3:4.

**Add this to every prompt (negative / avoid):**
> No extra fingers, no warped hands, no distorted buttons or collars, no mismatched sleeves, no plastic skin, no text or lettering, no brand marks, no heavy filters, no busy background.

**Model consistency line (reuse exactly in all shots of one piece):**
> Same model throughout: woman in her late 20s, South Asian, hair tied back, minimal jewellery. (For menswear: man in his early 30s, South Asian, short neat hair, light stubble.)

## Sizes and files
Photos are shown at about 720 x 964 on screen, and the zoom needs more, so export at double size. JPEG, quality 85 or higher, under 400 KB if possible (I will compress anyway).

| Slot | File | Ratio | Minimum size | Count |
|---|---|---|---|---|
| Product photos | `img/products/<slug>-1.jpg` to `-4.jpg` | 3:4 | 1440 x 1928 | 60 |
| Home hero, women | `img/hero-women.jpg` | 3:4 | 1200 x 1608 | 1 |
| Home hero, men | `img/hero-men.jpg` | 3:4 | 1200 x 1608 | 1 |
| Maker / story banner | `img/maker.jpg` | 16:9 | 2000 x 1125 | 1 |
| Shop Women and Shop Men tiles | `img/tile-women.jpg`, `img/tile-men.jpg` | 4:5 | 1200 x 1500 | 2 |
| Share preview | `img/og-share.jpg` | 1.91:1 | 1200 x 630 | 1 |
| Journal covers (optional) | `img/journal-1.jpg` to `-3.jpg` | 3:2 | 1600 x 1067 | 3 |

Keep the logo files you have now (`logo-light.svg`, `favicon.svg`). Do not regenerate the logo with AI; text in AI images is unreliable.

## Priority
1. Share preview and the two heroes (what people see first).
2. Maker banner and the two shop tiles.
3. Product photos, ideally real photographs of the actual pieces.
4. Journal covers, only when the Journal exists.

## Campaign and page images

**Home hero, women (`hero-women.jpg`)**
> [style block] A woman in a tailored chocolate-brown blazer dress with a pleated skirt walks through a sandstone arcade, three-quarter view, looking just off camera, warm light and long soft shadows, space above her head for a headline. Portrait 3:4.

**Home hero, men (`hero-men.jpg`)**
> [style block] A man in a crisp white shirt with French cuffs and navy trousers stands beside a tall green plant and a wooden chair in a quiet cream room, relaxed posture, hands visible and natural. Portrait 3:4.

**Maker / story banner (`maker.jpg`)**
> [style block, but 16:9] A woman in a cream waistcoat and trousers and a man in a navy shirt and trousers stand together in a stone-walled studio, a pattern table and fabric rolls behind them, honest and unposed. Wide 16:9, space on the left for text.

**Shop tiles (`tile-women.jpg`, `tile-men.jpg`)**
> [style block] Close, confident half-length portrait in a forest green and cream setting, one of the label's pieces in focus, calm expression. Portrait 4:5. (Women: tailored coat or blazer. Men: emerald shirt with white collar.)

**Share preview (`og-share.jpg`)**
> [style block, but 1.91:1] Wide editorial scene in deep green and cream with a model in a tailored brown co-ord set on the right and empty calm space on the left. No text in the image; the site adds the name.

**Journal covers (optional)**
> [style block, 3:2] (1) hands pinning fabric on a pattern table; (2) rolls of wool and satin in a window light; (3) a rack of tailored coats in a quiet studio. No faces needed.

## Product shots (4 per piece)

For each piece generate these four, then name them `<slug>-1.jpg` to `-4.jpg`:
1. **Front, full length.** Model standing straight, whole garment visible, plain sandstone or cream backdrop.
2. **Three-quarter or back view.** Shows the cut from the side or back.
3. **Detail close-up.** The one feature that matters (collar, cuff, pleats, buttons, embroidery).
4. **Styled or moving shot.** Walking or seated, shows how it falls. Or a clean fabric texture shot.

Prompt template:
> [style block] [model line] Wearing the **[PIECE]**: [your real description]. Shot [1/2/3/4]: [shot description from the list above]. [avoid block]

| Slug | Piece | Starting description (replace with real details) |
|---|---|---|
| `chocolate-blazer-pleated-dress` | Chocolate Blazer Pleated Dress | Tailored blazer bodice over a full pleated skirt, deep chocolate. Detail: lapel and waist seam. |
| `light-brown-vest-coat` | Light Brown Vest Coat | Long sleeveless coat, structured shoulders, sharp lapel, over a black top. Detail: lapel and button. |
| `emerald-shirt-white-collar` | Emerald Shirt with White Collar | Emerald green shirt, contrast white collar, French cuffs. Detail: collar and cuff link. |
| `chocolate-formal-co-ord-set` | Chocolate Formal Co-ord Set | Double-breasted blazer with matching wide-leg trousers, chocolate. Detail: buttons and trouser drape. |
| `black-full-sleeve-mini-dress` | Black Full Sleeve Mini Dress | Black mini dress, full sleeves, high neck. Detail: sleeve and neckline. |
| `black-gold-woollen-co-ord-set` | Black Gold Woollen Co-ord Set | Black woollen co-ord with gold buttons or trim. Detail: gold buttons. |
| `blush-embroidered-lehenga-choli` | Blush Embroidered Lehenga Choli | Blush pink lehenga choli with fine embroidery and a sheer dupatta. Detail: embroidery close-up. |
| `grey-woollen-midi-dress` | Grey Woollen Midi Dress | Grey wool midi dress. Detail: weave texture and waist. |
| `khaki-lapel-collar-top` | Khaki Lapel Collar Top | Khaki top with a lapel collar. Detail: collar. |
| `off-white-woollen-co-ord-set` | Off-White Woollen Co-ord Set | Off-white woollen co-ord with a vest and trousers. Detail: wool texture. |
| `red-satin-midi-dress` | Red Satin Midi Dress | Red satin midi dress. Detail: how the satin catches light. |
| `black-french-cuff-shirt` | Black French Cuff Shirt | Black shirt with French cuffs (men). Detail: cuff. |
| `chocolate-brown-formal-shirt` | Chocolate Brown Formal Shirt | Chocolate brown formal shirt (men). Detail: collar and placket. |
| `midnight-blue-french-cuff-shirt` | Midnight Blue French Cuff Shirt | Midnight blue shirt with French cuffs (men). Detail: cuff. |
| `white-maroon-contrast-shirt` | White Shirt with Maroon Contrast | Crisp white shirt with maroon piping at cuffs and collar (men). Detail: piping. |

## Check each image before sending it to me
- [ ] Right ratio and size, no text or logos in the picture
- [ ] Hands, fingers, ears and teeth look natural
- [ ] Buttons, seams and collars are symmetrical and match the real garment
- [ ] Colour matches the real fabric (compare to the real piece in daylight)
- [ ] Same model across the four shots of a piece
- [ ] File named exactly as in the table

Send them as a ZIP, or attach a folder, and I will compress them, add them to `img/`, update the site and push to GitHub.
