# Paul Peduzzi's Custom Window Tinting — Demo Marketing Site

Demo-first marketing site for **Paul Peduzzi's Custom Window Tinting**, an owner-operated automotive window tinting shop in Bradenton, FL. Built by Wilson Innovations to pitch a clean, premium marketing site. The business currently has no website.

## Live
- https://wilsoninnovations.net/paul-peduzzi-window-tinting/ (GitHub Pages; github.io URL redirects)

## Business facts used (from Google Business Profile — nothing invented)
- Phone: (941) 727-0118 — `tel:+19417270118` / `sms:+19417270118`
- Address: 5711 26th St W, Bradenton, FL 34207 (Manatee County)
- Rating: 4.9 stars across 66 Google reviews (shown; ≥4.4 threshold met)
- Category: automotive window tinting (GBP primaryType `car_repair`; 100% tint reviews)
- Owner: Paul Peduzzi (owner-operated; "Mr. Paul Peduzzi & Family"); customer states dealing with him "since 2005"
- Hours (real, limited 4-day schedule): Monday–Thursday 8:00 AM – 2:00 PM; Friday, Saturday, Sunday closed.
  Softened in display copy to "by appointment, Monday–Thursday"; JSON-LD lists only Mon–Thu 08:00–14:00 (honest).
- No email, no founding year asserted as fact, no warranty/film-brand claims (none published) — deliberately omitted.

## Reviews (verbatim from Google, lightly normalized for punctuation/caps; attributed as shown by Google)
- Diana H. — 2nd-time customer, meticulous detail (painter's tape on window controls, pushed-down window locks). Also used as the pull-quote.
- Rovel H. — 2018 Accord tinted very professionally.
- Monroe's Kitchen — customer since ~2005, many vehicles, "best work ever." (Displayed under the real Google author name; not a person's first/last name.)
- Dana A. — "Mr. Paul Peduzzi & family are the best window tinting company around."
- Braden-Tucky Man — many vehicles tinted, always top notch. (Real Google display handle.)

## Design (Tier 2 — "Platinum Smoke" night treatment)
- Fonts: **Spectral** (display serif) + **Albert Sans** (body), via Google Fonts.
- Palette: matte black + gunmetal canvas with a cool platinum-silver metallic accent (brushed-metal gradient text/CTAs) — derived fresh for this shop; distinct from the parallel wave sibling DJ's Tinting (crimson-on-black) and all 16+ tint siblings.
- Living cool platinum/gunmetal ambient glow (3 drifting blobs) + film grain; disabled under reduced motion / simplified <700px.
- Glass cards with cool glow edges, metallic gradient CTAs with shine sweep, one-shot blur/transform scroll reveals (all reduced-motion gated).
- Sections: sticky glass header (icon-only call button ≤600px, flush right), hero with ghost display type, glass stat band, benefits grid, "the work" feature, "any vehicle" feature, services grid, review pull-quote divider, reviews, visit/hours, CTA band, footer.
- No contact form, no bottom mobile call bar, no owner-personality section (factual references to Paul only).

## Photos (ALL the shop's own Google Business Profile photos — ZERO stock / ZERO Unsplash)
Fetched via Google Places Photos API from Paul Peduzzi's Custom Window Tinting's GBP, re-encoded with PIL (EXIF stripped, ≤350KB each, progressive JPEG). Because every image is the shop's own real work, there is no Unsplash/stock ID to dedup and no cross-build collision risk with the parallel DJ's Tinting build.

- `images/hero.jpg` — black Aston Martin DB9, tinted, chrome wheels (GBP author: Paul Peduzzi)
- `images/work.jpg` — gunmetal-silver Lotus, tinted, white shop wall (GBP author: Paul Peduzzi's Custom Window Tinting)
- `images/film.jpg` — black lifted Ford F-150 Platinum, dark tint (GBP author: Paul Peduzzi)
- `images/divider.jpg` — blue vintage Ford F-150, tinted (GBP author: Paul Peduzzi)
- `images/visit1.jpg` — silver Dodge Durango, tinted (GBP author: Paul Peduzzi's Custom Window Tinting)
- `images/visit2.jpg` — white Ford Fusion, dark tint (GBP author: Paul Peduzzi)

Painted-phone check: excluded one GBP photo (Bentley in garage) because a background truck carried a partial "WINDOW…" graphic with an illegible phone; all shipped photos carry no visible/painted phone number. GBP phone (941) 727-0118 is used everywhere in display text, tel:/sms: links and JSON-LD.

## Technical
- `noindex` meta (DEMO — remove when live; see comment in `<head>`).
- Open Graph + Twitter `summary_large_image`, absolute og:image (`images/hero.jpg`).
- AutomotiveBusiness JSON-LD (phone, address, honest Mon–Thu hours, aggregateRating 4.9/66).
- Semantic HTML, alt text, AA-contrast, reduced-motion reveals, lazy-loaded images, works from `file://`.

---
Website by [Wilson Innovations](https://wilsoninnovations.net)
