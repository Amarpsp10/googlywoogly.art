# 19 — Organic Growth Playbook (₹0 budget)

> **Project:** GooglyWoogly Art · `googlywoogly.art` · Instagram `@googlywoogly_arrtt` · WhatsApp `+91 63678 51899` · Jaipur
> **Written:** Sun 11 Oct 2026 · **Horizon:** 12 months (to Diwali 2027, Thu 28 Oct 2027) · **Owner tags:** **V** = Vanshika (founder/maker), **A** = Amar (engineering)
> **Status:** 🟢 Plan v1.1 — execute Phase 0 this week. Re-baseline targets after 4 weeks of data.
> **Companion:** [`docs/growth-plan/GooglyWoogly-Brand-Growth-Plan.pdf`](growth-plan/GooglyWoogly-Brand-Growth-Plan.pdf) (same content as the `.html` beside it) — the complete plan: this 12-month execution layer plus the long-term layer (Part 3 brand building, Part 4 SEO across every search surface, Part 5 visibility in AI assistants, Part 6 the 24-month roadmap and backlog A24–A48).
>
> **Thesis in one line:** *Every delivered gift is a billboard, every Reel is a storefront, every occasion is a product launch.* The site already works; growth now comes from (1) plugging the leaks that waste attention, (2) a daily content engine built around *sendable* gift ideas, (3) owning the Indian gifting calendar four weeks ahead of demand, and (4) turning each customer into the next customer's referrer.

---

## 0. How to use this document

1. **Phase 0 (this week) is non-negotiable** — it is pure leak-fixing; nothing in Phases 1–5 pays off until it is done.
2. Each task has an owner (**V**/**A**), an effort guess, and a "done when". Work top-down inside a phase.
3. The **calendar (§12)** drives everything seasonal. The rule: **content starts 4 weeks before an occasion, order cut-offs are published 10 days before, and the last 72 hours sell "ready-to-ship" and "Jaipur same-day" only.**
4. Re-read §15 (measurement) every Monday. Kill what doesn't move the scorecard; double what does.

---

## 1. Where we actually are (audit, 11 Oct 2026)

### 1.1 The business

| Fact | Detail |
|---|---|
| Who | Solo founder-maker (Vanshika Bhatia), home studio in Jaipur, runs everything from a phone |
| Model | Guest checkout → order captured **without payment** → founder confirms + collects payment on WhatsApp → made to order (2–5 days) → shipped pan-India |
| Catalog (live) | **19 listings = 12 distinct products**: String Art "Papa" ₹1,599 · String Art ₹2,299 · *Koe Aur Dooja* personalized magazine ₹400 · Mini illustrated frame ₹150 (A5 ₹320 / A4 ₹350 / A3 ₹750) · Currency-note "Money Cake" ₹1,800 · Kinder Joy bouquet ₹1,499 · Hand-written scrapbook folder ₹999 · Penguin bouquet ₹1,599 · Chocolate message board ₹999 · Ferrero Rocher cake stand ₹1,200 · Kids stationery hamper ₹1,599 · Teddy-bear bouquet ₹2,200 |
| Price architecture | ₹150 → ₹2,300; realistic AOV ≈ ₹1,000–1,600 (estimate — confirm from admin analytics) |
| Free shipping | Above ₹2,500 (higher than almost every single-item order, so it currently nudges nobody) |
| Lead time | All items "Made to order · 2–5 days" + 3–6 days courier = **5–11 days door-to-door**, while gift searches are mostly last-minute |
| Trust assets | Founder story, Jaipur craft narrative, WhatsApp human contact, 7-day return on ready-made, GST invoice on request (bulk) |
| Tooling | Next.js site on Vercel (fast), in-house analytics with UTM capture, newsletter capture, bulk-inquiry + contact forms, admin CMS — all at ₹0 |

**What the product mix is genuinely great at:** every hero SKU is *visual, emotional and personal* — exactly what Reels, Pinterest and WhatsApp forwards reward. The chocolate letter board, the magazine cover, the string-art reveal and the money cake are "watch-to-the-end" formats by nature.

### 1.2 Demand evidence (Google India autocomplete, pulled 11 Oct 2026)

The queries people actually type, mapped to what we sell:

| Demand cluster (autocomplete) | Our answer today | Gap |
|---|---|---|
| "gift for papa" → *birthday · retirement · **from first salary** · from daughter/son · anniversary · under 200* | String Art: Papa ₹1,599 | PDP copy says none of these words; no ₹200–500 "Papa" item |
| "gift for boyfriend/girlfriend" → *birthday · **under 500** · under 1000 · under 200 · anniversary · "boyfriend day"* | Magazine ₹400, Scrapbook ₹999, Chocolate board ₹999 | No occasion/recipient landing pages; "under 500" badge absent |
| "handmade scrapbook" → *for birthday · for boyfriend · photo album · ideas* | Scrapbook folder ₹999 | 7 duplicate URLs split the signal |
| "chocolate bouquet" → *near me · **under 200 · under 500** · for her/him · with flowers* | Kinder Joy ₹1,499, Ferrero stand ₹1,200 | No sub-₹500 chocolate item; bouquets filed under "Hampers" |
| "personalized magazine" → *gift · for anniversary · price · near me* ; "magazine gift for best friend" | *Koe Aur Dooja* ₹400 | Title doesn't contain "personalized magazine" |
| "chocolate message board" → *for boyfriend · for dad · for friend · for teacher* | Chocolate board ₹999 | Good product, thin page |
| "string art gift" → *for her/him · birthday · wedding · anniversary · **portrait** · teacher* | Two string-art SKUs | Portrait variant & teacher angle not offered |
| "stationery hamper" → *under 500 · under 300 · for kids · for teachers* ; "gift hamper for kids" → *rakhi · under 500* | Kids hamper ₹1,599 | Price point too high for the query |
| "corporate diwali gifts" → *for employees · under 500 · under 1000 · vendors · gurgaon* ; "diwali gifts for employees" → *under 300/350/500/700 · bulk* | `/bulk-orders` page | Corporate Gifting collection is **empty**; no price tiers shown |
| "wedding return gifts" → *under 200 · under 500 · wholesale · for guests* | Mini frames ₹150 | Not positioned as return gifts at all |
| "customized gifts jaipur" / "handmade gifts in jaipur" / "gift shop jaipur raja park" | Nothing local-specific | No Jaipur page, no Maps presence |
| "farewell gift for colleague/teacher", "gift for teachers under 100", "long distance gifts", "memory gift" | Scrapbook, magazine, frames | No pages target these |

**Reading:** demand is overwhelmingly *recipient × occasion × budget*. Our catalog maps onto it well, but the site exposes products only by *type* (category) — so Google and shoppers can't find us for the queries they use. Fixing that is the SEO plan (§11).

### 1.3 Leaks found on the live site (fix in Phase 0)

| # | Leak | Why it costs us | Fix (owner) |
|---|---|---|---|
| L0 | **Host conflict (found 11 Oct, P0):** `googlywoogly.art` answers every request with a **307 temporary redirect** to `www.googlywoogly.art`, while every canonical tag, `og:url`, Product JSON-LD `url`, all 46 sitemap URLs and `robots.txt` name the apex `googlywoogly.art` | The page tells Google "the real URL is the apex"; the server says "the apex is temporarily at www". Every sitemap URL redirects (Search Console files them under "Page with redirect"), and ranking signals split across two hosts | Vercel → Project → Settings → Domains: make `googlywoogly.art` serve the production deployment (no redirect) and set `www.googlywoogly.art` → **Redirect to `googlywoogly.art`, 308 Permanent**. No code change — the app already uses the apex everywhere (**A**, 5 min) |
| L1 | **9 duplicate product pages** created with admin "Duplicate" and never renamed: `premium-hand-written-scrapbook-folder-copy` … `-copy-copy-copy-copy-copy-copy` (×6), `personalized-chocolate-message-board-card-copy`, `dreamy-kids-stationery-surprise-hamper-copy`. All indexable, all in the sitemap, all shown in "You may also like" (a PDP shows 7 identical scrapbooks). | Duplicate content splits ranking signal, wastes crawl budget, looks broken to shoppers | Keep one canonical per product; either make the copies genuinely distinct (new title, photos, copy — e.g. "Scrapbook Folder — Anniversary edition") or **unpublish** them and add 301s from the copy slugs to the canonical (**V** in admin, **A** for redirects) |
| L2 | **URLs that no longer match the product**: seed products were edited in place — `/products/madhubani-hand-painted-wall-plate` is the *Kinder Joy Bouquet*, `/products/personalized-wooden-name-keychain` is the *Teddy Bear Bouquet* (page still says "Name to engrave (max 10 characters)", "Materials: Sheesham wood", "Care: keep dry"), `/products/terracotta-scented-candle-trio` is the *Money Cake*. Collection JSON-LD inherits the wrong URLs. | Relevance signal destroyed; share links read as the wrong product; wrong personalization prompt confuses buyers | Change the slug in the product editor (the editor already writes a **301 `Redirect`** on slug change — `app/admin/products/actions.ts`); fix the personalization label, materials and care fields (**V**, **A** verifies redirects) |
| L3 | **Seed testimonials still live** on the homepage: "Madhubani plate", "dinner set for a wedding gift", "Beautiful candles" — products that don't exist | A shopper who checks finds nothing → trust collapses exactly where it should compound | Replace with 6 real reviews from WhatsApp (with permission, first name + city) (**V** in admin → Testimonials) |
| L4 | **9 of 13 homepage category tiles lead to empty pages** (Bouquets, Key Chains, Wallet, Phone Cases, Playing Card, Combos, Glow Combos, Photo Strips, Fabric Paintings = "Nothing here yet"); the three bouquets sit under *Hampers*; *Corporate Gifting* collection = 0 items; *Diwali Gifting* = 2 bouquets | Dead-end clicks on the highest-traffic surface; empty pages indexed | Move bouquets to **Bouquets**; hide categories with 0 products from nav/home/sitemap automatically (**A**); fill Diwali + Corporate collections with real items (**V**) |
| L5 | Title tag double-brands when `metaTitle` already includes it: "Personalized Wooden Name Keychain · GooglyWoogly Art · GooglyWoogly Art", "Diwali Gifting · GooglyWoogly Art · GooglyWoogly Art" | Truncated, spammy-looking SERP titles | Strip the brand from stored `metaTitle` or skip the template suffix when present (**A**) |
| L6 | **Thin / ALL-CAPS descriptions** on the SKUs that should rank: String Art Papa = "STRING ART: EVERY PIECE IS CRAFTED WITH LOVE AND CARE" (also its meta description), Magazine = "Customized Magazines for all occasions", Mini Frame = "Customised as per your choice", Penguin Bouquet = *no description at all* | No keywords, no answers to pre-purchase questions → no rankings, lower conversion | Rewrite with the §11.3 template (**V** writes, **A** can draft) |
| L7 | Category slug typo `fabrric-paintings` | Looks careless in the URL bar and SERP | Rename + redirect (**A**) |
| L8 | Homepage "Instagram" grid is **simulated** — six stock/AI-style images (e.g. resin flower keychains we don't sell), not real posts | Instagram-savvy shoppers notice; the section can't drive follows | Replace with 6 real post thumbnails + post links managed in admin (**A** small feature, **V** picks posts) |
| L9 | Homepage counters "100+ Happy Customers · 500+ Gifts · 50+ Designs · 5★" are unverifiable | Fine for now, but tie them to real numbers so they can be defended (Consumer Protection e-commerce rules frown on unverifiable claims) | Update to true numbers quarterly (**V**/**A**) |
| L10 | Free-shipping threshold ₹2,500 vs. typical single-item cart ₹1,000–1,600 | Shipping fee on almost every order; the "free shipping" marquee promise feels hollow | Test ₹1,499 (two-item carts) or "free shipping above ₹999 this Diwali" (**V** decides, SiteSetting) |
| L11 | Brand-name collision: Google autocomplete for "googly woogly" is owned by an old **Pond's Cold Cream ad ("Googly Woogly Wooksh", 2009, revived 2020; Google spells it "woosh")** — "googlywoogly art" autocompletes to "googly art". Separately, **"Googly Woogly" is already a registered trademark of other owners in classes 28, 30, 35 and 41** (one is a gift seller in Jhunjhunu, Rajasthan) | Branded search leaks; entity confusion for Google and AI; a trademark conflict could force a rename later | Always write the full entity **"GooglyWoogly Art"** + `googlywoogly.art` everywhere (bios, pins, descriptions, captions, `Organization` JSON-LD `sameAs`); get a trademark attorney's clearance opinion **this month**, before packaging or logo spend (§16; Growth Plan PDF, Part 3.10) |
| L12 | Instagram handle `googlywoogly_arrtt` (double r, double t) is hard to say and type | Word-of-mouth loses people at the search box | Check availability of `googlywoogly.art` / `googlywooglyart` on Instagram; if free, migrate (Instagram keeps followers on rename). Otherwise print the handle *with* the spelling cue "arrtt (2 r, 2 t)" on inserts |
| L13 | **Default share image is an AI mockup:** `public/og-image.jpg` literally reads "Social Media Preview Image", has gibberish menu text, shows candles/mugs/crochet we don't sell, and is 1024×1024 while `app/layout.tsx` declares 1200×630 | It is the card WhatsApp, Instagram DMs and LinkedIn show for every homepage share — after the logo, the most-seen brand image we have | Replace with a real 1200×630 collage (String Art Papa, chocolate board, magazine cover) + logo + "Handmade personalised gifts · Jaipur" (**V** photos, **A** swaps the file) |
| L14 | **"Meet the Artist" photo looks AI-generated/stock** (`public/images/artist-vanshika.jpg`: studio-lit pink wall, clay pieces that aren't in the catalog) | If it isn't Vanshika, the homepage presents an invented founder at exactly the point where "a real person made this" is the reason to buy; shoppers, Google's quality guidelines and AI assistants all look for real people | Replace today with a real photo of Vanshika at her actual desk with real pieces; use the same photo on About, Instagram, LinkedIn and every directory profile (**V**) |
| L15 | **Product photos are inconsistent and some show customers' faces and names** (black letterbox bars on String Art Papa, cluttered home backgrounds, a real couple on the magazine sample, "HBD JANVY" on the chocolate board) | Inconsistent photos lower conversion and Pinterest/Google Images performance; showing a customer's face or name without written consent is a privacy and trust risk (DPDP Act 2023) | One backdrop, window light, 1:1 for the site and 4:5 for Instagram/Pinterest, no bars; get written consent on WhatsApp before using any customer photo, otherwise shoot your own sample (**V**) |

### 1.4 Constraints the plan respects

- **₹0 marketing budget**, free tools only (matches CANON §16.8).
- **One pair of hands.** Content cadence is designed around ~90 min/day plus a Sunday batch session.
- **No on-site payment** (CANON). This blocks two channels (Google Shopping free listings and a clean Instagram "checkout on website" shop) — see decision **G-1** in §17.
- Made-to-order lead time collides with last-minute gifting → the plan adds a small **ready-to-ship** line and **Jaipur same-day** rather than pretending the lead time away.

---

## 2. Strategy: four engines, one scorecard

```
 DEMAND CREATION                    DEMAND CAPTURE
 Instagram Reels (+ YouTube Shorts) Google (occasion pages, PDP SEO, local Jaipur)
 WhatsApp Status/Channel            Pinterest (evergreen gift-idea search)
 Collabs, micro-influencer barter   Brand entity + reviews
          \                              /
           \                            /
            →  SITE converts (trust, speed, "order by" dates, WhatsApp close)  →  ORDER
                                      |
                       RETENTION & REFERRAL LOOP (packaging insert, reaction UGC,
                       review ask, occasion reminders, B2B repeat)
```

**North-star metric (CANON §12):** weekly *confirmed* orders. Everything below is judged by whether it moves that number within one occasion cycle.

**Positioning to repeat everywhere:** *Handmade, personalised gifts from a Jaipur studio — made for your person, by a real person, delivered across India.*

**Five content pillars** (weekly mix in brackets): Making/process & ASMR (3) · Gift ideas by person × occasion × budget — built to be *sent* (2) · Reactions & customer stories (1) · Founder & studio life, honest BTS (1) · Proof — reviews, screenshots, repeat customers (woven into Stories daily).

---

## 3. Phase 0 — Week 1: fix the leaks and open the channels (Mon 12 → Sun 18 Oct)

> Goal: by Sunday night the site has no dead ends, no duplicates, no fake content, and every free channel exists with the same name, photo, bio and link.

### 3.1 Site hygiene (ordered)

| # | Step | Owner | Effort | Done when |
|---|---|---|---|---|
| 0.0 | **Fix the host conflict (L0)** in Vercel Domains: apex serves, www → 308 to apex; then resubmit `sitemap.xml` and URL-inspect 3 pages in Search Console | A | 15 min | `curl -I https://googlywoogly.art/` → 200; `curl -I https://www.googlywoogly.art/` → 308 to the apex |
| 0.1 | Rename the three mismatched slugs in the product editor: `madhubani-hand-painted-wall-plate` → `kinder-joy-chocolate-bouquet`, `personalized-wooden-name-keychain` → `teddy-bear-bouquet`, `terracotta-scented-candle-trio` → `currency-note-money-cake`; fix their personalization label / materials / care text | V | 30 min | Old URLs 301 to new; pages read correctly |
| 0.2 | Resolve the 9 duplicates: unpublish the `-copy` listings (or make each a real, distinct variant). Add 301s from each copy slug to its canonical | V + A | 1 h | Sitemap lists 12 products, each once |
| 0.3 | Re-categorise: Penguin/Teddy/Kinder Joy → **Bouquets**; Scrapbook/Magazine/Chocolate board → a new **Personalised Keepsakes** category (keep *Birthday Cards* only if real cards exist) | V | 20 min | No product sits in a category it isn't |
| 0.4 | Auto-hide empty categories from home tiles, nav and sitemap (`WHERE active product count > 0`); fix `fabrric-paintings` → `fabric-paintings` with redirect | A | 1–2 h | Homepage shows only populated tiles |
| 0.5 | Fix the double brand suffix in titles | A | 20 min | No title repeats "GooglyWoogly Art" |
| 0.6 | Replace seed testimonials with 6 real ones (first name + city + product + one concrete line); update the counters to true numbers | V | 45 min | Zero references to products we don't sell |
| 0.7 | Rewrite the 6 hero PDPs with the §11.3 template (String Art Papa, Magazine, Scrapbook, Chocolate board, Kinder Joy bouquet, Teddy bouquet); each gets 3 photos minimum (hero, detail, in-hand for scale) and a 10–20 s video | V (copy & media), A (drafts) | 4 h | Each PDP: ≥150 words, keyword in H1/title/first line, size, lead time, "what to send us", 3 FAQs |
| 0.8 | Fill **Diwali Gifting** (string art, money cake, hampers, mini frames as add-ons) and **Corporate Gifting** (3 price tiers: ₹299 / ₹499 / ₹999 per unit with MOQ 25) collections | V | 45 min | Both collections ≥ 6 items with collection descriptions |
| 0.9 | Lower the free-shipping threshold (decision L10) and make sure the cart shows "₹X away from free shipping" | V (setting), A (UI check) | 30 min | Marquee, cart and policy page agree |
| 0.10 | `Organization` JSON-LD: add `alternateName: "Googly Woogly Art"`, `sameAs` (Instagram, Pinterest, YouTube, WhatsApp link), `founder`, `areaServed: IN`; add `shippingDetails` to `Offer` | A | 1 h | Rich Results Test passes |

### 3.2 Channel setup (same bio, same photo, same link everywhere)

| # | Step | Owner | Done when |
|---|---|---|---|
| 0.11 | **Google Search Console** is already DNS-verified (a `google-site-verification` TXT record exists on the Namecheap DNS) — confirm both of you are Owners and read the *Pages* report. Add **Bing Webmaster Tools** (import from GSC): Bing shows no pages from the site today, and Bing's index also feeds Copilot, DuckDuckGo and other AI assistants (Growth Plan PDF, Part 5.2). Submit `sitemap.xml`; request indexing for the 12 PDPs and the populated categories | A | Both show the sitemap as "Success"; Bing lists the homepage |
| 0.12 | **Instagram**: switch to Business (if not), category "Gift Shop", bio = `Handmade personalised gifts · Jaipur → all India 🇮🇳 · Order on the site or DM · ships in 3–7 days`, link → `googlywoogly.art/links` (own link page, task A10) with UTM; Highlights: *Reviews · How to order · Papa · Couples · Corporate · Jaipur same-day · Behind the scenes*; turn on the professional dashboard + "Sends" in Insights | V | Bio, link, highlights live |
| 0.13 | **Facebook Page** (needed for Commerce Manager + WhatsApp link) with the same identity; link IG ↔ FB | V | Linked |
| 0.14 | **WhatsApp Business** app on the business number: profile (description, address hidden, website, email), **catalog** with all 12 products (price, 1–3 photos, link to PDP), greeting + away messages, quick replies (`/how` ordering steps, `/pay` UPI details, `/lead` lead times, `/track` tracking link), labels (*New lead · Quote sent · Confirmed · In production · Shipped · Review asked · Repeat*) | V | A stranger can DM "hi" and get the full flow without the founder typing |
| 0.15 | **Pinterest Business** account: claim `googlywoogly.art` (meta tag/HTML file — A), enable Rich Pins (our Product JSON-LD qualifies), create boards: *Gifts for Boyfriend · Gifts for Girlfriend · Gifts for Papa & Mumma · Anniversary Gifts · Birthday Gifts under ₹1000 · Rakhi · Diwali Gifts · Wedding Return Gifts · Corporate Gifting India · Scrapbook & Letter Ideas*. (The Verified Merchant Program is wait-listed for India — don't block on it.) | V + A | Site claimed, 10 boards, first 30 pins |
| 0.16 | **YouTube** channel "GooglyWoogly Art" (same avatar/banner), Shorts enabled, link in description | V | Exists, 3 Shorts uploaded |
| 0.17 | **LinkedIn**: founder profile headline "Founder, GooglyWoogly Art — handmade corporate & personal gifting from Jaipur" + a Company page | V | Both live |
| 0.18 | **Threads** (auto-created from Instagram): cross-post text + image versions of gift ideas | V | Active |
| 0.19 | **Google Business Profile** — *only if* you will genuinely hand-deliver or allow studio pickup in Jaipur (Google excludes online-only businesses; a service-area listing with hidden address is legitimate when you travel to customers). If yes: create as service-area business "Jaipur", category *Gift shop / Handicraft*, products added, start collecting reviews. If no: skip; do not risk a suspension | V | Verified listing or an explicit "no" |
| 0.20 | Create the **UTM convention** (§15.2) and the 6 standard links (bio, story, reel caption, WhatsApp status, pinterest, email) | A | Links documented in admin notes |

### 3.3 Assets to produce this week (V)

- 20 product photos on a clean background + 20 lifestyle/in-hand shots (phone is fine; daylight by a window, same spot every time).
- Record **raw process footage of every order** from now on (phone on a ₹300 tripod). This is the content bank; never ship an order without 60 s of footage.
- A 15-second founder intro clip ("Hi, I'm Vanshika, I make every gift by hand in Jaipur") — reused as the Reel ending, Pinterest profile video, YouTube trailer.
- Packaging insert card (A6): *"Made by hand in Jaipur for you. Scan to see how it was made → tag @googlywoogly_arrtt (2 r, 2 t) in your reaction video and get ₹100 off your next gift."* QR → `googlywoogly.art/links?utm_source=insert`.

---

## 4. Phase 1 — Diwali / Bhai Dooj sprint + content engine launch (Mon 19 Oct → Tue 10 Nov)

> Verified dates (Drik Panchang): **Karwa Chauth Wed 28 Oct · Dhanteras Fri 6 Nov · Diwali Sun 8 Nov · Bhai Dooj Tue 10 Nov · Children's Day Sat 14 Nov**. Pan-India order cut-off for Diwali arrival ≈ **Thu 29 Oct**; Bhai Dooj ≈ **Sat 31 Oct**; after that sell *ready-to-ship* and *Jaipur same-day* only.

### 4.1 Offer

- **Diwali hero set:** String Art (home décor gifting), Money Cake (Dhanteras/weddings), Mini-frame **sets of 3** (₹399 — new sub-₹500 entry), hampers; "Diwali for the team" corporate tiers.
- **Bhai Dooj set:** Chocolate message board "for my brother/sister", Kinder Joy bouquet mini (₹499 — new), scrapbook.
- **Karwa Chauth set (28 Oct):** Teddy bouquet, scrapbook, magazine "cover story: us". Cut-off Thu 22 Oct pan-India; Mon 26 Oct Jaipur.
- Make a **ready-to-ship** shelf: 10 mini-frame sets, 5 chocolate boards (un-personalised base, name added in 1 h), 5 Kinder Joy minis → marked `in_stock` so PDPs say "ships in 24 h".

### 4.2 Content (daily, from Mon 19 Oct)

- **1 Reel/day**, batch-shot on Sundays (7 per session, 2 h). Mix: 3 making · 2 gift ideas (sendable) · 1 reaction/proof · 1 founder.
- **Diwali-specific series:** *"Making N hampers for a Jaipur startup in 48 h"* (corporate proof), *"Diwali gifts for employees under ₹500 — handmade edition"* (sendable to HR), *"Money cake, but legal: how we fold notes without damaging them"*, *"What ₹1,599 buys your Papa this Diwali"*.
- **Stories 3–5/day:** order packing, poll ("Papa or Mumma string art next?"), countdown sticker to the cut-off, review screenshots, "ready-to-ship today".
- **WhatsApp Status daily** (the highest-view free channel you own — every past customer who saved the number sees it): one product, one price, "reply ORDER".
- **Pinterest 5 pins/day** (schedule on Monday): product pins to PDPs with keyword titles ("Handmade Diwali gift for employees under ₹500 India").
- **YouTube Shorts:** repost each Reel with a search-style title ("How I make string art | handmade gift Jaipur").
- **Email #1 (Studio Letter):** "Diwali order cut-offs + 3 gifts that ship in 24 h" to all subscribers (Thu 22 Oct).

### 4.3 B2B push (corporate Diwali closes early — start Mon 19 Oct, stop quoting new work Fri 30 Oct)

- Build a one-page **corporate sheet** (PDF + `/bulk-orders` content): 3 tiers (₹299 mini frame + card / ₹499 chocolate board / ₹999 hamper), MOQ 25, branding options, 7–10 day lead time, GST invoice on request, two photos per tier.
- **Outreach list (50):** Jaipur startups and IT offices (Bhamashah Techno Hub ecosystem, coworking spaces), schools (Children's Day/Teachers' gifts), hospitals and clinics, CA/law firms, wedding planners & decorators (money cakes, return gifts). Channels: LinkedIn DM + WhatsApp (where a number is public) + walk-in with 3 samples for the 10 nearest.
- Script (LinkedIn/WhatsApp, 60 words): *"Hi {name}, I'm Vanshika — I run GooglyWoogly Art, a small Jaipur studio making handmade gifts. For Diwali we do personalised sets from ₹299/unit (MOQ 25), branded with your logo, delivered in 7–10 days with GST invoice. Here's a 1-page sheet. Would a sample for {company} help? Happy to drop one by this week."*
- Post one **"delivered" case** (photo + numbers) on LinkedIn and Instagram per corporate order.

### 4.4 Engineering support this phase (A)

- A8 **Occasion pages** `/gifts/[slug]` from `Product.occasions` (+ hub `/gifts`) with curated intro text, product grid, FAQs, internal links; first 8: `diwali`, `bhai-dooj`, `karwa-chauth`, `for-papa`, `for-boyfriend`, `for-girlfriend`, `under-500`, `corporate-diwali`.
- A9 **"Order by {date} for {occasion}"** banner on PDP/cart, configured in SiteSetting (next occasion + cut-off + Jaipur cut-off).
- A10 Own **link-in-bio page** `/links` (buttons with UTMs: Shop · Ready to ship · Papa · Couples · Corporate · WhatsApp · Reviews) — keeps traffic and analytics on our domain.
- A16 Real "From Instagram" grid (admin-managed 6 images + URLs).
- A17 Confirm **orders-by-source** appears in admin analytics (sessions already capture UTM/referrer; join via `Order.session`).

**Phase 1 exit:** Diwali + Bhai Dooj orders confirmed and shipped on time; ≥ 21 Reels published; 150+ pins; corporate sheet sent to 50 contacts; occasion pages indexed in GSC.

---

## 5. Phase 2 — Wedding season, Christmas/New Year, SEO asset build (Wed 11 Nov → Sun 10 Jan 2027)

> Dates: Children's Day Sat 14 Nov · **Dev Uthani Ekadashi Fri 20 Nov** (wedding muhurats resume; peak ≈ 20 Nov–mid Dec, then a Kharmas pause ≈ 16 Dec–14 Jan — approximate, verify muhurats) · Christmas Fri 25 Dec · New Year Fri 1 Jan · Lohri Wed 13 Jan · Makar Sankranti Thu 14 Jan · Republic Day Tue 26 Jan (corporate).

### 5.1 Offer & products

- **Weddings (Jaipur is a destination-wedding city — this is the local unfair advantage):** Money cake (shagun), mini-frame **return gifts at ₹149/₹199 in lots of 25+**, couple magazine cover ("Vogue-style save-the-date"), scrapbook "our story" for the couple.
- **Christmas / Secret Santa / New Year:** "under ₹500 Secret Santa" set (magazine ₹400, mini frame set ₹399, chocolate board mini ₹499), office New Year hampers (B2B), "2026 → 2027 memory scrapbook".
- Launch the **₹499 line properly**: Kinder Joy mini bouquet, chocolate board mini (A5), scrapbook card (single panel). This is the entry point the autocomplete data screams for.

### 5.2 Content

- Series: *"Return gifts under ₹200 guests actually keep"*, *"A money cake for a Jaipur wedding — start to finish"*, *"Secret Santa under ₹500, handmade"*, *"Year in review: every gift I made in 2026"* (strong send/save content), *"Packing the last orders before Christmas"*.
- **Pinterest is now the priority seeding channel for Valentine's** (pins take 6–10 weeks to gain traction): from **1 Dec**, 10 Valentine's pins/day — teddy bouquet, chocolate letter, scrapbook, magazine, "gift per day of Valentine's week".
- First **long YouTube video** (8–12 min): "How I run a handmade gifting studio from Jaipur — a Diwali order from DM to delivery". Evergreen trust asset; link in bio for a week.

### 5.3 SEO asset build (A + V)

- A15 **Gift guides** (`/guides/[slug]`, CMS page type "guide"; or ship E29 blog): first 10 —
  1. Gift for Papa from your first salary: 12 ideas he'll keep
  2. Handmade gifts for boyfriend under ₹1,000 (India)
  3. Handmade gifts for girlfriend under ₹500
  4. Wedding return gifts under ₹200 guests actually keep
  5. Secret Santa gifts under ₹500 (handmade, ships in 24 h)
  6. Valentine's week gift plan: one gift a day under ₹2,000
  7. How to write a scrapbook letter (templates + prompts)
  8. Explosion box vs scrapbook vs magazine: which gift when
  9. Corporate Diwali & New Year gifts under ₹500 per employee
  10. Last-minute gifts from Jaipur: what ships in 24 h
  Each: 800–1,200 words, real photos, products embedded, FAQ, internal links to occasion pages; author = Vanshika (person entity).
- A12 **Reviews on PDPs** (pull E22 forward, light version): founder enters WhatsApp reviews with consent (name, city, product, date, screenshot in admin), displayed on PDP + `aggregateRating` only when ≥ 3 genuine reviews exist on that product. Review ask script in §14.3.
- A13 **"Drop a hint"** button on PDPs (opens WhatsApp with a prefilled "I'd love this 🎁 {url}") — a wishlist for a site without accounts; every tap is a referral to a buyer.
- A11 **Product feeds** (`/feeds/pinterest.csv`, `/feeds/meta.csv`) generated from the DB — used for Pinterest catalogs (if available to the account) and the Meta catalog behind Instagram product tags.
- A22 **Jaipur page** `/jaipur` ("Handmade gifts in Jaipur — same-day hand delivery & studio pickup") with `LocalBusiness`/`areaServed`, linked from footer; the GBP (if created) points here.
- Keep requesting indexing for every new page in GSC; check *Pages* report weekly for "Duplicate/Not indexed".

**Phase 2 exit:** ≥ 8 occasion pages + 10 guides indexed; GSC impressions trending up week over week; ≥ 15 genuine reviews live; ready-to-ship shelf proven; ≥ 500 Valentine's pins seeded by 10 Jan.

---

## 6. Phase 3 — The Valentine's week machine (Mon 11 Jan → Sun 14 Feb 2027)

> Rose Day Sun 7 Feb · Propose Day Mon 8 · Chocolate Day Tue 9 · Teddy Day Wed 10 · Promise Day Thu 11 · Hug Day Fri 12 · Kiss Day Sat 13 · **Valentine's Day Sun 14 Feb**. This is the single best week of the year for *this* catalog (teddy bouquet, chocolate letter, scrapbook, magazine, penguin bouquet).

### 6.1 Offer

- **One product per day** mapping (the content and the landing page follow it): Rose Day → mini frame "rose" illustration / crochet-rose add-on · Propose Day → magazine "cover story: will you?" · Chocolate Day → chocolate message board · Teddy Day → teddy bouquet · Promise Day → scrapbook of promises · Hug Day → penguin bouquet · Kiss Day → chocolate board mini · Valentine's → the full "7-day box" bundle (pre-order, ₹2,999–3,999).
- **Cut-offs:** pan-India orders close **Wed 3 Feb** (staggered dispatch 4–9 Feb); Jaipur same-day until **Sat 13 Feb**; ready-to-ship (chocolate boards, mini frames, penguin bouquets) until stock lasts — publish the countdown on every PDP (A9).
- Capacity plan: cap personalised orders per day (e.g., 8) and show "slots left" — scarcity that is *true*.

### 6.2 Content (from Mon 11 Jan — 4 weeks out)

- Reels: *"Valentine's week, one gift a day, all under ₹2,000"* (sendable to partners — the entire point), *"He said he doesn't like gifts. Then he read this."* (chocolate letter), *"Long-distance? Here's what arrives on time"*, *"POV: your boyfriend actually planned Valentine's week"*, *"Making 40 teddy bouquets this week"*, daily *"orders left today: N"* Stories.
- Collabs: 6 micro-creators (couple/relationship/college niches, 3k–30k followers, Jaipur/Delhi/Pune/Bengaluru) receive the 7-day box in the **first week of January**; deliverable = 1 collab Reel + 2 Stories with link sticker + "paid partnership" label (gifted = branded content under Meta rules); track with UTM + code word.
- WhatsApp: broadcast to opt-in past customers **20 Jan** ("plan it now, we make it by hand"), **1 Feb** (last date), **8 Feb** (ready-to-ship + Jaipur).
- Email sequence: 20 Jan ideas · 1 Feb last date · 8 Feb last-minute.
- Pinterest: keep 10 pins/day; the December seeding should now be returning outbound clicks.

**Phase 3 exit:** Valentine's week = the best-selling week to date; a documented capacity number; 6 creator collabs with attributed orders; a reaction-video bank for the next year.

---

## 7. Phase 4 — Compounding (Mon 15 Feb → Wed 30 Jun 2027)

> Women's Day Mon 8 Mar · Holi Mon 22 Mar (Holika Dahan 21 Mar) · wedding muhurats ≈ 15 Jan–13 Mar and Apr–early Jul (approximate) · farewell/graduation season Mar–May · board results May–Jun · **Mother's Day Sun 9 May** · **Father's Day Sun 20 Jun** · corporate onboarding peaks Apr & Jul.

- **Products:** *String Art: Mumma* + *Papa* portraits (Mother's/Father's Day heroes), "first salary gift for Papa" bundle, farewell scrapbooks for colleagues/teachers, graduation magazine covers, Women's Day team gifts (B2B), Holi "colour-safe" mini hampers, wedding return-gift lots.
- **SEO:** reach **50 landing pages** (occasion × recipient × budget) and **25 guides**; refresh the 2026 guides with 2027 dates; add "near me" Jaipur pages for *gift shop Jaipur*, *customised gifts Jaipur*, *return gifts Jaipur*.
- **Influencer barter at scale:** 4–6 sends per month; keep only creators who produced ≥ 1 attributed order; build a "creator wall" highlight.
- **UGC library:** every reaction video (with permission) is tagged by product/occasion; reuse as Reels, pins, PDP media, and corporate decks.
- **B2B:** onboarding-kit pitch to HR in April (Q1 joiners) — "personalised welcome kit with the joiner's name, ₹499–₹999, 10-day lead time"; Women's Day team gifts in late Feb; Teachers' Day school outreach begins in July.
- **Local Jaipur:** one weekend pop-up or college fest per month (Manipal University Jaipur, JECRC, IIS, Poornima), QR to `/links?utm_source=popup`; 5 cafés display a mini-frame set with a "made in Jaipur, scan to order" card; wedding planners get a return-gift sample kit.
- **Experiment budget (optional, not required):** if ₹3–5k/month ever exists, spend it only to boost the single best-performing Reel in the 72 h before an occasion cut-off. Everything else stays organic.

---

## 8. Phase 5 — Festive 2027 with assets in hand (Thu 1 Jul → Sun 14 Nov 2027)

> Friendship Day Sun 1 Aug · Hariyali Teej Wed 4 Aug · **Raksha Bandhan Mon 16 Aug** · Janmashtami Wed 25 Aug · Ganesh Chaturthi ≈ Sat 4 Sep (verify) · Teachers' Day Sun 5 Sep · Daughters' Day Sun 26 Sep · Navratri ≈ 30 Sep–8 Oct (verify) · Dussehra Sat 9 Oct · **Karwa Chauth Mon 18 Oct** · **Dhanteras Tue 26 Oct · Diwali Thu 28 Oct · Bhai Dooj Sat 30 Oct** · Children's Day Sun 14 Nov.

- Rakhi is the second-biggest window for *this* catalog (chocolate boards "for my brother", Kinder Joy minis for kid brothers, scrapbooks, magazine "sibling edition", stationery hampers "rakhi gift for kids"). Content from **Mon 12 Jul**; pan-India cut-off **Thu 5 Aug**.
- Corporate Diwali 2027 outreach starts **1 Sep** with the 2026 case studies and photos; aim for 5 repeat corporate accounts.
- Re-run the Phase 1 playbook with the content bank, reviews, occasion pages and creator relationships built during the year.

---

## 9. Channel playbooks

### 9.1 Instagram (primary demand engine)

- **Ranking reality (Mosseri, Jan 2025; widely reported through 2026):** Reels are ranked mainly by **watch time, likes per reach and sends per reach**; sends (DM shares) are the strongest path to non-followers. So every Reel is built to be *sent*: gift ideas addressed to a specific person ("send this to the one who still gifts mugs"), and the CTA is "send" or "save", never "link in bio".
- **Trial Reels:** use for every new hook — it's shown to non-followers first; promote the ones that beat your median.
- **Structure of a making Reel:** 0–1 s finished piece in hand (the payoff first) → 1–3 s the hook text → 3–25 s process at 2–4× speed with 2–3 "scene changes" → final 3 s reaction/packing + spoken CTA. 20–35 s total. Native captions always (sound-off viewing).
- **Hook bank (Hinglish is fine; write how customers talk):** "POV: tumne Papa ke liye kuch khud banwaya" · "A ₹400 gift that beats a ₹4,000 one" · "I turned their love story into a magazine cover" · "Reading your letter… in chocolates 🍫" · "This is what ₹999 of handwritten love looks like" · "Packing order #___ for a boyfriend in Pune who forgot the anniversary" · "Jaipur se Bengaluru tak — handmade, 4 din me" · "Don't gift a mug. Gift this." · "String art takes 300 nails. Watch all of them." · "Your first-salary gift for Papa, sorted." · "If he forgets dates, give him this" · "Wedding return gifts under ₹200 that guests keep" · "Last-minute gift? These ship in 24 h" · "Rate this gift idea 1–10" · "Diwali gifts for your team under ₹500 — handmade edition".
- **Collab posts** with every creator *and with customers who post reactions* (ask them to make you a collaborator — their followers see it in-feed).
- **Broadcast Channel** "GooglyWoogly Studio": drops, cut-off dates, "ready-to-ship today" — one message a day max.
- **DM playbook:** reply to every comment with a question; reply to DMs within 2 h (business hours); move purchase intent to WhatsApp with a prefilled link; never argue price in comments — answer with "DM'd you the options".
- **Comment-first routine (15 min/day):** leave genuinely useful comments on 10 posts by larger gifting/relationship/wedding/Jaipur creators within 30 minutes of their posting; profile visits follow.
- **Shops/product tags:** set up a Meta catalog (Commerce Manager, "checkout on website", domain verified) and tag products in Reels/posts so the tap goes straight to the PDP. India has long had Shops without native checkout; the requirement that products be purchasable on the site is a grey zone with the WhatsApp-pay model — set it up, and if review rejects it, revisit after decision G-1.
- **Measure:** reach from non-followers %, sends per reach, profile visits → website taps (target ≥ 8%), saves. Not follower count.

### 9.2 WhatsApp (where the money is actually closed)

- Business app profile + catalog + quick replies + labels (Phase 0). The catalog link `wa.me/c/916367851899` goes in bio and inserts.
- **Status daily** — treat it like a Story for people who already bought (the warmest audience you have).
- **Broadcast lists** (≤ 256 contacts each, only people who saved your number and said yes to updates — ask in the delivery message): 3 broadcasts per occasion (ideas · last date · last-minute). Keep a "no updates" label and honour it (DPDP).
- **WhatsApp Channel** (public, one-to-many) as a secondary drop feed for people who don't follow Instagram.
- **Order flow scripts:** see §14.1. The confirmation message always includes the delivery date and the "order by" date for the next occasion.
- **Review + UGC ask** 2 days after delivery (§14.3). Every screenshot goes into Highlights and, with consent, onto the PDP.

### 9.3 Pinterest (evergreen gift-idea search)

- 5–10 pins/day for 90 days, then 3–5/day. Mix: product pins (image + price → PDP), video pins (Reels), idea-style pins ("Valentine's week plan"), guide pins (→ `/guides`).
- Title formula: `{Product type} gift for {recipient} — {occasion} | handmade in India | ₹{price}`; description 2–3 sentences with 4–6 natural keywords and the brand entity.
- Boards named with search terms (not cute names). Pin to the most specific board first, then re-pin to broader ones 3–5 days later.
- Expect traffic to show 6–10 weeks after seeding → seed Valentine's in December, Rakhi in June, Diwali in August.

### 9.4 YouTube (search durability)

- Every Reel → Short with a *search* title ("How to make a chocolate message board | personalised gift under ₹1000"). Add product + "order on googlywoogly.art" in the description and pinned comment.
- One long video a month: process documentaries and "how a handmade business works" — these rank for years and bring commissions and corporate leads.

### 9.5 Google (capture)

- **Technical:** GSC + Bing, clean sitemap (12 PDPs, populated categories, collections, occasion pages, guides), redirects for all old slugs, no empty pages indexed, `Product` + `Offer` (+ `shippingDetails`, `hasMerchantReturnPolicy`) schema, `Organization` entity with `sameAs`, breadcrumb schema (present), `FAQPage` on `/faq` and FAQ blocks on PDPs/occasion pages.
- **Content:** occasion pages + guides (§11) — written by the maker, with original photos (image search is a real gifting channel; name files and alt text descriptively).
- **Merchant Center / Shopping tab:** **not now.** Google requires shoppers to "fully complete the checkout process" with a conventional payment method on the site; our checkout intentionally stops before payment. Apply only after decision **G-1** (optional UPI/Razorpay at checkout). Until then, Shopping-tab visibility is unavailable organically.
- **Local:** `/jaipur` page + GBP (only if service-area eligible) + reviews with city names; "same-day hand delivery in Jaipur" is a differentiator nobody in the autocomplete set owns.

### 9.6 LinkedIn + corporate (highest order value)

- Founder posts 2×/week: a delivered corporate case, a process story, a gifting-budget tip for HR ("₹500/employee, handmade, personalised — how it's done").
- Outreach 10 messages/day in the 3 weeks before each B2B window (Diwali, New Year, Women's Day, Q1/Q3 onboarding, Teachers' Day for schools). Always offer a sample.
- Keep a tracked pipeline in the admin bulk-inquiries list (status, quote, follow-up date). Repeat accounts are the goal: ask for the next occasion at delivery.

### 9.7 Email (owned, cheap, underrated)

- Move subscribers to a free tier sender (e.g., Brevo, 300 emails/day) once the list passes what Gmail SMTP comfortably sends; until then the existing transport works.
- **Studio Letter** every 2 weeks: one story, one drop, one date to remember. Plus 3-email occasion sequences (ideas · last date · last-minute).
- Lead magnets that match the products: "Letter prompts for scrapbooks (PDF)", "2027 Indian gifting calendar wallpaper".

### 9.8 Marketplaces (discovery, with eyes open)

- **Etsy** reopened to Indian sellers in mid-2025 but for **international sales only** (USD payouts via Payoneer, GSTIN + PAN required) — a V2 international channel, not a 2026 priority.
- **Amazon Karigar** needs GSTIN and invites price comparison; consider only after GST registration and with a distinct, non-personalised sub-range.
- **Meesho** = price race to the bottom; skip.
- Rule: marketplaces may advertise the brand, but personalised work and repeat relationships stay on our site/WhatsApp.

### 9.9 Communities (light touch)

- Reddit (r/india, r/jaipur, relationship/gifting threads) and Quora: answer "gift for X under ₹Y" questions with genuinely useful lists; brand in profile, link only when a sub allows. 30 min/week, no more.

---

## 10. The hack list (legal, high-leverage) — ranked by impact ÷ effort

| # | Hack | Why it works | Effort |
|---|---|---|---|
| H1 | **The recipient loop**: insert card + QR in every parcel, discount on *their* first order, "scan to see it being made" | The receiver is a pre-qualified prospect who just experienced the product | Low |
| H2 | **Reaction UGC ask** in the delivery message ("send me their reaction, I'll feature it") → collab-post the reaction | Reaction videos are the highest watch-time format in gifting; collab = free reach into the sender's network | Low |
| H3 | **"Packing order #N for …" daily series** — anonymised story of each order | Episodic content compounds; buyers share "my order" Reels; proof of a living business | Low |
| H4 | **Send-optimised gift ideas** addressed to a person ("send this to your sister") | Sends/reach is the top non-follower signal | Low |
| H5 | **Trial Reels for every new hook**, keep only winners | Free A/B testing on non-followers | Low |
| H6 | **"Drop a hint" WhatsApp button on PDPs** | Turns wanters into referrers without accounts or wishlists | Low (A13) |
| H7 | **Occasion countdown + "order by" dates on PDP/cart** | Converts the lead-time weakness into urgency; cuts "will it arrive?" DMs | Med (A9) |
| H8 | **Ready-to-ship shelf** (10–20 units of 3 SKUs) | Captures last-minute demand (most gift searches) and makes "ships in 24 h" content possible | Med |
| H9 | **Occasion × recipient × budget landing pages** | Matches how India searches ("gift for boyfriend under 500") | Med (A8) |
| H10 | **Pinterest volume seeding a quarter ahead** | Evergreen traffic from a platform with buying intent and little Indian handmade competition | Med |
| H11 | **Collab posts with customers** (not just creators) | Each customer's followers = your best lookalike audience | Low |
| H12 | **WhatsApp Status as the daily "second feed"** | Highest view rate per follower of anything you own; zero algorithm | Low |
| H13 | **Comment-first on bigger creators within 30 min of posting** | Borrowed attention from relevant audiences | Low |
| H14 | **Micro-creator barter with "paid partnership" label + UTM/code word** | Cheap reach with attribution; the label is required and also raises credibility | Med |
| H15 | **Co-giveaway with a complementary small brand** (candles, jewellery, café) once a quarter, tied to a real occasion | Shared audiences; keep rare to avoid freebie-seekers | Low |
| H16 | **Jaipur same-day + studio pickup** | A real local moat; feeds Maps/local SEO and wedding planners | Low |
| H17 | **Wedding-planner & decorator partnerships** (money cakes, return-gift lots) | Jaipur is a wedding capital; planners buy repeatedly | Med |
| H18 | **Corporate "sample on us" outreach three weeks before each B2B window** | One ₹499 sample converts to 25–200 units | Med |
| H19 | **Google review harvesting via WhatsApp 2 days after delivery** (if GBP exists) | Reviews with city names = local + trust | Low |
| H20 | **Own link page `/links`** instead of Linktree | Analytics, speed, SEO, control; every button UTM-tagged | Low (A10) |
| H21 | **Long-form YouTube "how it's made"** monthly | Search-durable trust; commissions and B2B leads for years | Med |
| H22 | **Year-end "every gift I made" recap** and "most-loved of 2026" | Save/send magnets; also a product-research tool | Low |
| H23 | **Entry price point at ₹399–499 in every category** | Autocomplete says "under 500" is the dominant budget | Med (V making) |
| H24 | **Sibling/parent "edition" naming** ("Bhai edition", "Papa edition", "First-salary edition") | Lets one product rank and convert for many recipient queries | Low |
| H25 | **Capacity scarcity that is true** ("8 personalised slots left this week") | Urgency without lying; protects quality | Low |
| H26 | **Brand entity hygiene** — full name + domain everywhere, `sameAs`, same avatar | Wins the branded SERP from the Pond's ad over time | Low |
| H27 | **Threads cross-posting** of text gift-idea lists | Free extra surface; text lists get shared | Low |
| H28 | **Reply to comments with a Reel** on the top 10 questions ("Does it ship to Kerala?", "How long?") | Turns FAQ into reach | Low |

**DO-NOT-DO (platform ToS or Indian law):** buying followers/likes/views; engagement pods; mass unsolicited WhatsApp broadcasts (DPDP + WhatsApp bans); fake or incentivised-for-positive reviews, or `aggregateRating` not backed by on-page reviews (Google manual action); calling anything "handmade" that isn't; using Kinder/Ferrero/Cadbury logos as your own branding (descriptive product names are fine); stapling/pinning/writing on currency notes in money cakes (RBI Clean Note Policy — use clips/bands); scraping or DM-spamming competitor followers; doorway pages (every landing page must have unique, useful content); hiding the business identity/address/grievance contact (Consumer Protection (E-Commerce) Rules 2020).

---

## 11. SEO plan

> This section covers the first 90 days. The long-term SEO system (full topical map, content engine, links and mentions, local, images/video, Hindi/Hinglish) and visibility in AI assistants are in the **Growth Plan PDF, Parts 4–5** (`docs/growth-plan/`).

### 11.1 Keyword → page map (first 30 targets)

| Target query family | Page | Type |
|---|---|---|
| handmade gifts for boyfriend / under 500 / under 1000 | `/gifts/for-boyfriend`, `/gifts/under-500`, `/gifts/under-1000` | occasion/budget pages |
| handmade gifts for girlfriend / gift hamper for girlfriend under 500 | `/gifts/for-girlfriend` | occasion page |
| gift for papa (birthday, retirement, first salary, from daughter) | `/gifts/for-papa` + String Art Papa PDP + guide #1 | page + PDP + guide |
| gift for mummy / mom birthday / parents anniversary | `/gifts/for-mom`, `/gifts/anniversary` | pages |
| personalized magazine gift / magazine gift for best friend | Magazine PDP (retitle: "Koe Aur Dooja — Personalised Magazine Gift") | PDP |
| handmade scrapbook for birthday / boyfriend / memories | Scrapbook PDP + guide #7 | PDP + guide |
| chocolate message board for boyfriend / dad / teacher | Chocolate board PDP ("…for Boyfriend, Dad, Sister, Teacher") | PDP |
| chocolate bouquet under 500 / teddy bouquet / penguin bouquet | Bouquets category + ₹499 mini PDP | category + PDP |
| string art gift / portrait / anniversary / teacher | String Art category + both PDPs | category |
| corporate diwali gifts under 500 / diwali gifts for employees bulk | `/gifts/corporate-diwali` + `/bulk-orders` + Corporate collection + guide #9 | page + collection |
| wedding return gifts under 200 / under 500 | `/gifts/wedding-return-gifts` + guide #4 | page + guide |
| rakhi gift for brother under 500 / bhai dooj gift for sister | `/gifts/rakhi`, `/gifts/bhai-dooj` | pages |
| karwa chauth gift for wife/husband | `/gifts/karwa-chauth` | page |
| stationery hamper under 500 / gift hamper for kids | Kids hamper PDP + ₹599 mini | PDP |
| farewell gift for colleague / teacher | `/gifts/farewell` | page |
| long distance gifts / memory gift | `/gifts/long-distance` | page |
| customized gifts jaipur / handmade gifts in jaipur / gift shop jaipur | `/jaipur` | local page |
| last-minute gifts / gifts that ship in 24 h | `/gifts/ready-to-ship` + guide #10 | page |

### 11.2 Title/description formulas

- **PDP title:** `{Product} – {primary query} (₹{price})` → brand suffix added by the template once. Example: *String Art: Papa – Personalised String Art Gift for Dad (₹1,599)*.
- **Meta description (≤155 chars):** benefit + personalisation + lead time + Jaipur. Example: *Hand-nailed string-art portrait of "Papa", personalised with his name. Made to order in 4 days in Jaipur, shipped across India. Gift-ready packaging.*
- **Occasion page title:** `{N} handmade gifts for {recipient} {occasion/budget} | GooglyWoogly Art`.

### 11.3 PDP description template (150–300 words, every product)

1. **One line that names the thing and who it's for** (keywords naturally): "A hand-written scrapbook folder for your boyfriend's birthday, anniversary or long-distance 'I miss you'."
2. **What makes it ours** (handmade detail, materials, size in cm, weight).
3. **What to send us** (names, 6–12 photos, your letter — or we help you write it), and how (WhatsApp after ordering).
4. **Lead time + order-by for the next occasion** ("Made in 3 days. Order by 3 Feb for Valentine's delivery anywhere in India; Jaipur same-day until 13 Feb").
5. **Packaging & care.**
6. **3 FAQs** (Does it ship to my city? Can I add a gift message? What if a photo is low-quality?).
7. **Maker line:** "Made by hand in Jaipur by Vanshika Bhatia."

### 11.4 Technical checklist (A)

GSC + Bing verified · sitemap clean (no duplicates/empty pages) · 301s for every renamed slug · `Product`+`Offer`+`shippingDetails`+`hasMerchantReturnPolicy` · `Organization` `sameAs`/`alternateName` · `FAQPage` on `/faq` · descriptive image filenames/alt text · occasion/guide pages in sitemap with `lastmod` · Core Web Vitals checked in GSC monthly (the site's TTFB is already ~250 ms in-region) · `noindex` on `/search`, `/cart`, `/checkout`, `/track` (already disallowed in robots — add `noindex` too).

---

## 12. The 12-month occasion calendar (dates verified via Drik Panchang unless marked ≈)

Rules: **content start = D−28**, **pan-India order cut-off = D−10** (make 2–5 d + ship 3–6 d), **Jaipur same-day/pickup until D−1**, ready-to-ship until stock lasts.

| Date | Occasion | Who → whom · hero products | Content start | Pan-India cut-off |
|---|---|---|---|---|
| Wed 28 Oct 2026 | Karwa Chauth | husband → wife (and wife → husband) · teddy bouquet, scrapbook, magazine | now (late) | Thu 22 Oct |
| Fri 6 Nov | Dhanteras | family/business · money cake, string art, mini-frame sets | now | Tue 27 Oct |
| Sun 8 Nov | **Diwali** | everyone; **corporate** · hampers, string art, corporate tiers | now | Thu 29 Oct (corporate quotes close 30 Oct) |
| Tue 10 Nov | Bhai Dooj | sister ↔ brother · chocolate board "bhai", Kinder Joy mini, scrapbook | now | Sat 31 Oct |
| Sat 14 Nov | Children's Day | parents/schools → kids · stationery hamper, Kinder Joy mini | Mon 19 Oct | Wed 4 Nov |
| Fri 20 Nov → ≈ 15 Dec | Wedding season I (Dev Uthani onwards) | couples, families, planners · money cake, return-gift lots, couple magazine | Mon 26 Oct | rolling, 10 days before each date |
| Fri 25 Dec | Christmas / Secret Santa | friends, offices · under-₹500 set, hampers | Fri 27 Nov | Tue 15 Dec |
| Fri 1 Jan 2027 | New Year | offices, clients, friends · corporate hampers, "2026 memory" scrapbook | Fri 4 Dec | Tue 22 Dec |
| Wed 13 / Thu 14 Jan | Lohri / Makar Sankranti | family · mini hampers, frames | Thu 17 Dec | Mon 4 Jan |
| Tue 26 Jan | Republic Day (corporate week) | companies → employees · branded minis | Tue 29 Dec | Sat 16 Jan |
| Sun 7 → Sun 14 Feb | **Valentine's week** (Rose 7, Propose 8, Chocolate 9, Teddy 10, Promise 11, Hug 12, Kiss 13, Valentine's 14) | partners · one product per day, 7-day box | Mon 11 Jan | **Wed 3 Feb** (Jaipur until Sat 13 Feb) |
| Mon 8 Mar | Women's Day | companies → teams, friends · frames, chocolate boards, "women who…" magazine | Mon 8 Feb | Fri 26 Feb |
| Mon 22 Mar | Holi (Holika Dahan 21 Mar) | family/friends · colourful mini hampers | Mon 22 Feb | Fri 12 Mar |
| Mar → May | Farewell / graduation season | students, colleagues, teachers · scrapbooks, magazine covers, frames | Mon 1 Mar | rolling |
| ≈ Apr → early Jul | Wedding season II | as above | Mon 15 Mar | rolling |
| Sun 9 May | **Mother's Day** | children → mothers · String Art "Mumma", scrapbook, magazine | Mon 12 Apr | Thu 29 Apr |
| Sun 20 Jun | **Father's Day** | children → fathers · String Art "Papa", first-salary bundle, chocolate board "Papa" | Mon 24 May | Thu 10 Jun |
| Sun 1 Aug | Friendship Day (and "Girlfriend Day") | friends, partners · magazine "best friend edition", frames | Mon 5 Jul | Thu 22 Jul |
| Wed 4 Aug | Hariyali Teej | husband → wife · teddy bouquet, scrapbook | Wed 7 Jul | Sun 25 Jul |
| Mon 16 Aug | **Raksha Bandhan** | sister ↔ brother · chocolate board "bhai", Kinder Joy mini, stationery hamper, magazine "sibling edition" | Mon 12 Jul | **Thu 5 Aug** |
| Wed 25 Aug | Janmashtami | family · mini frames (Krishna illustrations) | Wed 28 Jul | Sun 15 Aug |
| ≈ Sat 4 Sep (verify) | Ganesh Chaturthi | family/home · frames, décor | Mon 9 Aug | ≈ 25 Aug |
| Sun 5 Sep | Teachers' Day | students/schools → teachers · chocolate board "teacher", mini frames in lots | Mon 9 Aug | Thu 26 Aug |
| Sun 26 Sep | Daughters' Day | parents → daughters · magazine, scrapbook | Mon 30 Aug | Thu 16 Sep |
| Sun 3 Oct | "Boyfriend Day" (micro-occasion, real search volume) | partners · magazine, chocolate board | Mon 6 Sep | Thu 23 Sep |
| ≈ Thu 30 Sep → Fri 8 Oct (verify) · Sat 9 Oct | Navratri · Dussehra | family · frames, décor | Mon 6 Sep | Mon 20 Sep |
| Mon 18 Oct | Karwa Chauth | as 2026 | Mon 20 Sep | Fri 8 Oct |
| Tue 26 Oct · **Thu 28 Oct** · Sat 30 Oct | Dhanteras · **Diwali** · Bhai Dooj | as 2026, with corporate repeat accounts | **Wed 1 Sep** (corporate), Mon 27 Sep (consumer) | Mon 18 Oct (Diwali), Wed 20 Oct (Bhai Dooj) |
| Sun 14 Nov | Children's Day | as 2026 | Mon 18 Oct | Thu 4 Nov |
| Always | Birthdays · anniversaries · housewarming · newborn · retirement · "just because" | evergreen pages + ready-to-ship shelf | continuous | 24-h dispatch for ready-to-ship |

---

## 13. Engineering backlog for growth (A) — prioritised

| ID | Item | Why | Effort | Phase |
|---|---|---|---|---|
| A0 | Host conflict fix (L0): apex primary, www → 308 | Every other SEO item depends on one canonical host | XS (config) | 0 |
| A1 | Verify slug-change redirects for the 3 renamed products; add redirects for the 9 `-copy` slugs (one-off script or tiny admin "Redirects" screen) | L1, L2 | S | 0 |
| A2 | Auto-hide empty categories/collections from home, nav, sitemap; `fabric-paintings` rename + redirect | L4, L7 | S | 0 |
| A3 | Title template: don't double-append the brand | L5 | XS | 0 |
| A4 | `Organization` `sameAs`/`alternateName`; `Offer.shippingDetails` + `hasMerchantReturnPolicy`; made-to-order `availability` → `InStock` + `handlingTime` (today `lib/seo/jsonld.tsx` emits `PreOrder`, which Google reads as an unreleased product; `MadeToOrder` isn't supported); `noindex` on utility routes | SEO/entity | S | 0 |
| A5 | GSC/Bing verification (DNS) + sitemap `lastmod` | Measurement | XS | 0 |
| A6 | True counters on the homepage (from DB or SiteSetting) | L9 | XS | 0 |
| A8 | Occasion pages `/gifts/[slug]` + `/gifts` hub (from `Product.occasions`, curated copy + FAQs in admin) | §11 | M | 1 |
| A9 | "Order by {date} for {occasion}" banner (PDP + cart) from SiteSetting; "ships in 24 h" badge for in-stock | H7, H8 | S | 1 |
| A10 | `/links` own link-in-bio page with UTM'd buttons | H20 | XS | 1 |
| A16 | Admin-managed "From Instagram" grid (6 images + URLs) | L8 | S | 1 |
| A17 | Orders-by-source report (join `Order.session` UTM) in admin analytics | §15 | S | 1 |
| A11 | Product feeds (`/feeds/pinterest.csv`, `/feeds/meta.csv`) | Pinterest catalog, Meta catalog/tags | S | 2 |
| A12 | Reviews light (E22): admin-entered, consent-flagged, PDP display, `aggregateRating` when ≥ 3 | Trust, SEO | M | 2 |
| A13 | "Drop a hint" WhatsApp share button on PDP | H6 | XS | 2 |
| A15 | Guides (`/guides/[slug]`, CMS type "guide") or E29 blog | §11 | M | 2 |
| A22 | `/jaipur` local page + `LocalBusiness`/`areaServed` | Local | S | 2 |
| A18 | Ready-to-ship flag + capacity ("slots left this week") display | H8, H25 | S | 2 |
| A20 | Newsletter export/sync to a free sender (Brevo) + occasion sequences | §9.7 | S | 2 |
| A23 | Corporate catalogue page + PDF, case snippets, tiers | §4.3 | S | 1–2 |
| A19 | **Decision G-1:** optional on-site UPI/Razorpay payment at checkout (WhatsApp stays default) | Unlocks Google Shopping free listings + clean Instagram Shop; raises close rate | M–L | 3 (if approved) |
| A24–A48 | Long-term SEO and AI-search backlog (homepage entity data, `InStock` + shipping/return data instead of `PreOrder`, IndexNow, explicit AI-crawler policy, founder/press/reviews pages, share images, image/video SEO, AI-referral channel, reminders, Hindi pilot, NRI pages, optional llms.txt) | see Growth Plan PDF, Part 6.3 | — | 0–5 |

---

## 14. Scripts & templates

### 14.1 WhatsApp order flow (quick replies)

- **New order received (auto email exists; this is the human touch):** "Hi {name}! Vanshika here from GooglyWoogly Art 🎁 Got your order {GW-…} for {product}. Please send {personalisation inputs}. It'll be ready by {date} and reach {city} by {date}. Pay via UPI {id} or link — once paid I start making it. ✨"
- **In production:** "Started yours today — here's a peek 👀 {photo}. Dispatching {date}."
- **Shipped:** "On its way! Track: {link}. Expected {date}. Could I ask a tiny favour once it arrives? 🙏"
- **Delivered + 2 days (review + UGC):** see 14.3.

### 14.2 Delivery insert card (A6)

*Made by hand in Jaipur, for you.* Scan to watch it being made ▢QR▢ · Post the reaction & tag **@googlywoogly_arrtt** (2 r, 2 t) → ₹100 off your next gift · Order again: googlywoogly.art · WhatsApp +91 63678 51899

### 14.3 Review + UGC ask (D+2)

"Hope {recipient} loved it! 🥹 Two quick things: (1) a 1-line review I can put on the site (name + city ok?), and (2) if you filmed their reaction, send it over — I'll feature it (and make you a collaborator so your friends see it). Either one gets you ₹100 off the next gift. Thank you for supporting a small Jaipur studio 💛"

### 14.4 Micro-creator barter DM

"Hi {name}, love your {specific post}. I'm Vanshika — I handmake personalised gifts in Jaipur (GooglyWoogly Art). I'd love to make you {product} with {personalisation} for Valentine's week, no strings beyond one collab Reel + 2 Stories with the link sticker (and the paid-partnership tag, as per Instagram rules). Your followers get free gift wrap with code {NAME}. Can I send it this week?"

### 14.5 Corporate pitch (LinkedIn/WhatsApp, 60 words)

See §4.3. Attach the 1-page sheet; offer a sample; propose a 15-minute call only after they reply.

### 14.6 Pinterest pin copy

Title: *Handmade scrapbook gift for boyfriend birthday — personalised, India (₹999)*. Description: *A hand-written scrapbook folder with his photos and your letters, made to order in Jaipur by GooglyWoogly Art and shipped across India in 3–7 days. Perfect anniversary, birthday or long-distance gift. Tap to order on googlywoogly.art.*

---

## 15. Measurement & operating rhythm

### 15.1 Weekly scorecard (Monday, 20 minutes)

| Metric | Source | Direction / target (adopt now, re-baseline after 4 weeks) |
|---|---|---|
| Confirmed orders (north star) · placed orders · WhatsApp close rate | Admin orders | close rate ≥ 60% (CANON D-5) |
| Sessions by source (instagram / pinterest / google / whatsapp / email / direct) | Admin analytics (UTM) | +20% month over month |
| Place-order conversion · add-to-cart rate | Admin funnel | ≥ 1% · ≥ 8% (D-5) |
| AOV · repeat-customer share | Admin | AOV → ₹1,500; repeat ≥ 15% by month 6 |
| GSC impressions · clicks · top queries · pages indexed | Search Console | clicks 0 → 300/month by Jan; → 1,500/month by Jun |
| Reach (non-follower %), sends/reach, profile visits → website taps | Instagram Insights | non-follower reach ≥ 50%; taps ≥ 8% of visits |
| Outbound clicks | Pinterest Analytics | visible by week 8, then +15% weekly |
| WhatsApp conversations started · catalog views | WhatsApp Business stats | track |
| Bulk inquiries · quotes sent · won | Admin CRM | ≥ 1 corporate win per B2B window |
| Reviews collected · UGC clips collected | Admin / highlights | 2 reviews + 1 clip per week |

### 15.2 UTM convention (every link, no exceptions)

`utm_source` = instagram | pinterest | youtube | whatsapp | email | linkedin | insert | popup · `utm_medium` = bio | story | reel | dm | status | broadcast | pin | short | newsletter | qr · `utm_campaign` = `{occasion}-{yyyymm}` (e.g. `valentines-202702`, `evergreen`) · `utm_content` = the asset id (reel date/slug).

### 15.3 Daily / weekly / monthly rhythm (V)

- **Daily (≈ 90 min):** post 1 Reel · 3–5 Stories · 1 WhatsApp Status · 15 min comment-first · reply all DMs/comments · schedule tomorrow's 5 pins · film today's orders.
- **Sunday (2–3 h):** batch-shoot 7 Reels · write captions/hooks · plan Stories · check the calendar for the next cut-off.
- **Monday (45 min):** scorecard · GSC pages report · pick the 2 best Reels to remake as variants · schedule the week's pins and the Threads/LinkedIn posts.
- **Monthly:** 1 long YouTube video · 4–6 creator sends · 10–20 corporate messages for the next B2B window · 2 new guides with A · 2 new occasion pages · one co-giveaway at most · update counters/testimonials.

### 15.4 Decision rules

- A Reel format with < 50% of your median watch time after 6 attempts is retired; the top 20% get three variants each.
- A creator who produces 0 attributed orders after 2 sends is retired.
- A landing page with impressions but CTR < 1% after 4 weeks gets a new title/description; a page with no impressions after 8 weeks is merged into a stronger one.
- Any channel that fails to deliver a confirmed order within two occasion cycles gets demoted to "repost only".

---

## 16. Risks & compliance

- **Brand name and trademark:** Google's suggestions for "googly woogly" belong to a Pond's Cold Cream ad ("Googly Woogly Wooksh"), which isn't a registered mark. The real risk is the register: per QuickCompany's copy (11 Oct 2026), "Googly Woogly" marks are held by others in **class 28** (5179278, a gift seller trading as Googly Woogly in Jhunjhunu, Rajasthan, registered to 2031 — highest risk), **class 30** (4876780), **class 35** (2891223/2891224, Haridwar; renewal was due 29 Jan 2025) and **class 41** (4146923). Get a trademark attorney's clearance opinion this month; if it allows, e-file "GOOGLYWOOGLY ART" word + googly-eye logo in classes 16, 20 and 35 (₹4,500 per class as an individual = ₹13,500; expect a class-35 objection); if not, pick a more distinctive device mark or rename while it's cheap. (Not legal advice.)
- **Third-party brands in product names** (Kinder Joy, Ferrero Rocher, Dairy Milk): descriptive use is normal; never use their logos/artwork as part of our branding or imply partnership.
- **Money cake:** RBI Clean Note Policy — never staple, pin, glue or write on notes; use clips/bands; say so on the PDP.
- **Consumer Protection (E-Commerce) Rules 2020:** display legal name, address, contact, grievance officer, return/refund and shipping policies, country of origin; keep claims verifiable (L9).
- **DPDP / WhatsApp:** broadcasts only to people who opted in; honour opt-outs; store consent.
- **Platform policies:** branded-content label for gifted collabs; no fake reviews; `aggregateRating` only from real on-page reviews; no automation that mass-DMs.
- **GST:** bulk/corporate buyers want GST invoices and marketplaces require GSTIN; plan registration before the 2027 corporate season regardless of turnover threshold (CANON V1 item).
- **Capacity/burnout:** the cadence above is the ceiling, not the floor — protect making time; capacity caps (H25) are a feature.

---

## 17. Decisions and inputs needed

| ID | Decision / input | Owner | Recommendation |
|---|---|---|---|
| G-1 | Add an **optional** on-site UPI/Razorpay payment at checkout (WhatsApp confirmation stays the default path)? Changes CANON "no on-site payment". | V (business), A (build) | **Yes, in Phase 3 (Feb–Mar 2027)**: it unlocks Google Shopping free listings and a clean Instagram shop, raises close rate for strangers, and costs only per-transaction fees. It is also the entry ticket to AI shopping in India: AI Mode's shopping features (live in India since 7 Apr 2026) draw on Merchant Center, which requires a conventional payment method at checkout (Growth Plan PDF, Part 5.6). |
| G-2 | Free-shipping threshold: ₹2,500 → ₹1,499 (or occasion promos above ₹999)? | V | ₹1,499 |
| G-3 | Launch the ₹399–499 entry line (mini frame set, chocolate board mini, Kinder Joy mini, scrapbook card)? | V | Yes, before Bhai Dooj |
| G-4 | Jaipur same-day/pickup as a real offer (enables GBP + local pages)? | V | Yes, Mon–Sat, cut-off 2 pm |
| G-5 | Instagram handle migration if `googlywoogly.art` / `googlywooglyart` is available? | V | Yes (followers are retained on rename) |
| G-6 | Pull E22 (reviews) and occasion pages/guides forward from V1 into Phases 1–2? | A | Yes — they are the growth plan's SEO and trust backbone |
| Input | Current baseline: Instagram followers + average reach, monthly orders (placed/confirmed), monthly sessions, newsletter size | V/A | Needed to turn §15.1 directions into absolute targets |
| Input | Access: GSC, Instagram Insights, WhatsApp Business stats | V | Weekly scorecard |

---

### Sources consulted (11 Oct 2026)

- Festival dates: Drik Panchang monthly festival pages for Oct/Nov 2026 and Aug/Oct 2027 (`drikpanchang.com/festivals/month/…`), Holi 2027 via the Drik Panchang Hindu calendar.
- Google Merchant Center: "Follow Merchant Center guidelines to keep your account approved" (products must be purchasable through the online store; users must "fully complete the checkout process" with a conventional payment method); "Free listings for products"; "Add a checkout link for your products".
- Pinterest: "Verified Merchant Programme" (India page shows a waiting list).
- Instagram ranking signals: Mosseri (Jan 2025) as reported by SocialPilot, eclincher, ContentGrip (2026).
- Google Business Profile eligibility: Google's "Guidelines for representing your business on Google" (online-only businesses are not eligible; service-area businesses are).
- Etsy India status (third-party logistics/seller guides, 2025): reopened for international-only sales via Payoneer.
- Demand data: Google India autocomplete (gl=in) for ~65 seed queries, pulled 11 Oct 2026.
