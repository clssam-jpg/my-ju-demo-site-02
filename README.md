# Jaya Uni'ang — FMCG Edition (Bright Red Theme) · v3

A refreshed take on the original site, re-skinned in a vibrant red palette tuned for the FMCG (Fast-Moving Consumer Goods) industry.

## Changelog · v3 (this revision)

- **WhatsApp floating action button (FAB)** added to all 21 pages. Bottom-right corner, fixed position, official WhatsApp green (`#25D366`), with a continuous pulse halo to draw attention without being obnoxious. On hover, a small white tooltip slides in reading "Need help? **Chat with us**". On mobile (<768px) the tooltip is hidden to save space and the button shrinks slightly.
- **WhatsApp info card** added at the top of the contact page sidebar (and the home page's contact section sidebar). Green gradient card with the WhatsApp icon next to the "Chat on WhatsApp" heading, the head-office number in italic display type, and a white "Start Chat" button. Decorative blurred circles in the background give it depth without distracting from the message.
- **WhatsApp shortcuts in the footer** — small green WhatsApp icon next to each of the four warehouse phone numbers (KK, Tawau, Sandakan, Lahad Datu). Each links to that branch's own WhatsApp via `wa.me`.
- **Pre-filled message** — every WhatsApp link uses `wa.me/<number>?text=Hello%20Jaya%20Uni%27ang%2C%20I%27d%20like%20to%20make%20an%20enquiry.` so the user lands in WhatsApp with the message already drafted; they just tap send.

### WhatsApp link format used

Each link follows the official wa.me deep link spec:
- KK HQ: `https://wa.me/60887717773?text=...`
- Tawau: `https://wa.me/60897778551?text=...`
- Sandakan: `https://wa.me/60897214248?text=...`
- Lahad Datu: `https://wa.me/60897882170?text=...`

The format works seamlessly on iOS, Android, and desktop (opens WhatsApp Web). Numbers are in international format with no `+` or hyphens, which is what wa.me requires. To change the phone number later, edit the `whatsapp-fab` link in each HTML file or do a global find-replace on `wa.me/60887717773`.

## Changelog · v2

- **Logo replaced.** The placeholder "U" tile was swapped for the new Uniang shield emblem (`assets/uniang-logo.png`) on all 21 pages, header and footer.
- **Overall size scaled down ~20%.** Hero title clamp `3rem–6.5rem` → `2.2rem–4.4rem`; section titles `2.4rem–4.2rem` → `1.85rem–2.9rem`; base font 16px → 15px; section padding 8rem → 5.5rem; container 1340px → 1240px. The whole hero (eyebrow + title + lede + CTAs + credentials) now fits above the fold on a typical 1080p browser.
- **Operating hours** updated to **Mon–Fri · 8:00 – 17:00**.
- **Beaufort branch removed** everywhere: SVG dot, route line, dist-list item on home + contact + distribution pages, footer warehouse list, dedicated prose section on distribution.html, hero badge ("5 regions" → "all of Sabah"), hero credentials count (5 → 4), copy mentions ("from Beaufort to Tawau" → "from Kota Kinabalu to Tawau", "five warehouses" → "four warehouses" throughout), and incidental mentions in vision-mission and careers.

## Changelog · v1 (original red-theme reskin)

---

## Why this palette for FMCG

FMCG is the loudest aisle in the supermarket. Brands in this space lean hard on red because red is empirically the most effective color for grabbing attention on a crowded shelf, signaling appetite/freshness, and conveying urgency (Coca-Cola, KFC, Nestlé, Lay's, Pringles, Vinamilk, Maggi, Lifebuoy, Colgate — the list is long). The previous burgundy/saffron felt like a heritage trading-house masthead. Bright red repositions the same business as a confident, modern distributor that belongs on a modern retail shelf.

Red alone is a brand stop sign. To keep the system trustworthy (distribution is, after all, a B2B partnership business), the palette is anchored by two supporting hues:

| Token | Hex | Role |
|---|---|---|
| `--red` | `#E11D2E` | Primary — buttons, accents, italic display, brand mark |
| `--red-deep` | `#8B0A18` | Top bar, footer, depth on red surfaces |
| `--blue` | `#1E40AF` | Secondary — eyebrow labels, hover states, trust signals |
| `--gold` | `#F59E0B` | Sparing accent — map pins, gold pull-quote marks, badges |
| `--white` | `#FFFFFF` | Canvas — keeps the page from feeling shouty |
| `--cream` | `#FFF8F5` | Soft sections — about, contact, subhero backgrounds |

The red-white-blue triad has a long FMCG track record (Pepsi, Domino's, Lay's). White as the dominant canvas keeps red as a punch rather than a wall — important on a 4,000+ word marketing site where shouting at the user for 5 minutes would be exhausting. Gold appears only where the original had its strongest accent moments (map pins, "NEW" badges, the pullquote opening mark), preserving the editorial flair without diluting the new identity.

### Alternative palettes worth considering

If a stakeholder wants to push further, here are three other red-led directions that work for FMCG distribution:

1. **Red + Charcoal + Bone** — drops the blue, picks up `#1A1A1A` charcoal and `#F4EFE6` bone. Reads more premium / artisan, less mass-market. Good if the catalog skews toward gourmet or imported.
2. **Crimson + Mustard Yellow + Off-white** — a McDonald's / Lay's / Burger King energy. Maximum appetite appeal, slightly less corporate. Good for an F&B-only brand, possibly loud for a household-care line.
3. **Tomato Red + Forest Green + Cream** — heritage grocery (think Whole Foods × Italian deli). Trustworthy, slightly upscale. Risky for plastic-packaging which dilutes the food cues.

Current pick (red + royal blue + white) is the most defensible across all three product pillars (F&B, household, packaging) without favoring any one.

---

## Typography

| | Before | After |
|---|---|---|
| Display | Instrument Serif | **Fraunces** |
| Body | Bricolage Grotesque | **Plus Jakarta Sans** |

Fraunces gives the same editorial-italic warmth as Instrument Serif but with more weight and presence on a brighter background. Plus Jakarta Sans is rounder and slightly friendlier than Bricolage — better paired with a high-saturation color system. Both are Google Fonts, free to ship.

Italic display use is preserved as the signature device — every section title still has an italicized emphasis word in red — but the color contrast against pure white is sharper now than against the previous cream.

---

## What's been preserved

- Every page, every URL, every piece of copy
- All product imagery (888, Alif, D'Jack, Diapex, EpalJac, Premier, F&N, plastic packaging shots)
- Navigation structure (sticky header, dropdown for Story, footer columns)
- All micro-interactions (hover lifts, marquee, value-row underline reveal, IntersectionObserver scroll reveals)
- The Sabah SVG map and its 5 warehouse markers — just recolored
- Form behavior on the contact page

## What's been refreshed

- Color tokens throughout the CSS
- Header marquee is now royal blue with gold sparkles between items (was saffron with burgundy sparkles)
- Hero ornament — was saffron disk, now royal blue disk with a white border
- Value section background — was burgundy, now bright red
- CTA banner — was burgundy with saffron button, now bright red with gold button
- Stamp on the about visual — was saffron, now red with white border
- All form fields, buttons, dropdowns updated to match
- Sabah map background brightened from burgundy to a red gradient, pins recolored to gold
- Footer gets a thin red→blue→red gradient bar at the very top edge

---

## File layout

```
Design2/
├── index.html              ← Home
├── about/                  ← Our Story, Heritage, Vision/Mission, Values
├── products/               ← Catalog index + category pages + 8 brand detail pages
├── distribution.html       ← The 5-warehouse network page
├── customers.html
├── careers.html
├── contact.html
└── assets/
    ├── css/main.css        ← Single stylesheet (~2,200 lines)
    ├── js/main.js          ← Header shadow + mobile nav + scroll reveal + tab toggle
    └── *.png / *.jpg       ← Reused product photography
```

## Backwards compatibility

The CSS keeps the old variable names (`--burgundy`, `--saffron`, `--ivory`, `--blush-light`, etc.) as aliases mapped to the new palette. Any inline `style="..."` in the HTML that referenced the old tokens (and there are several dozen) continues to work without modification.

## Browser support

Modern evergreen browsers (Chrome 91+, Safari 14+, Firefox 90+, Edge 91+). Uses CSS Grid, custom properties, `aspect-ratio`, `clamp()`, `IntersectionObserver`. No build step required — open `index.html` and it runs.
