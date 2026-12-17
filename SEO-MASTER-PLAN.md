# Agile Legal Solutions® — Master SEO & Content Architecture Plan
**Domain:** `https://www.agiletrademarkfiling.com`  
**Practice Heritage:** Established 2017 | Led by Advocate Arun Kumar Jha (Delhi High Court & Trade Marks Registry, Dwarka)  
**Main Chambers:** 2nd Floor, Garg Trade Center (G3S Mall), Sector 11, Rohini, New Delhi 110085  
**Google Business Profile (GBP):** Agile Legal Solutions - Trademark & Patent Attorney (4.9 ★★★★★ | 54 Google Reviews)  
**Last Updated:** December 17, 2026

---

## 1. Executive Summary & GSC Analysis

### 1.1 The Indexing Diagnosis (Nov 30, 2026 GSC Export & Hosting Audit)
* **GSC Status (Nov 30, 2026):** `Indexed: 19` | `Not indexed: 15` (`Alternate page with proper canonical tag: 8` [Failed], `Page with redirect: 6` [Failed], `Redirect error: 1` [Failed], `Discovered - currently not indexed: 0` [Passed], `Crawled - currently not indexed: 0`).
* **Hosting Reality (GitHub Pages vs `.htaccess`):**
  * DNS (`agilelegalsolutions.github.io`, `185.199.108-111.153`) and live HTTP headers (`Server: GitHub.com`) confirm the site is hosted on **GitHub Pages**, which **ignores `.htaccess` completely**.
  * Because `.htaccess` is not executed, `/index.html`, `/index`, and `/<slug>.html` return **HTTP 200 OK** with `<link rel="canonical">` pointing to the extensionless URL -> causing the **8 `Alternate page with proper canonical tag` (Validation: Failed)** entries.
  * Because `CNAME` switched from apex `agiletrademarkfiling.com` to `www.agiletrademarkfiling.com` on Oct 15, 2026, legacy non-www and `http://` URLs return **301** -> causing the **6 `Page with redirect` (Validation: Failed)** entries (expected behavior for non-preferred variants).
  * Trailing-slash URLs (`/slug/`) return **HTTP 404** on GitHub Pages, and legacy non-www trailing-slash or unreachable `agileipr.com` links trigger **1 `Redirect error`**.
* **Edge Fix Required (Outside Repo):** Place **Cloudflare Free DNS/Proxy** in front of GitHub Pages with Single Redirect Rules (using Free-plan expressions, no regex needed):
  1. **Index cleanup (`301` Static):** Filter `http.request.uri.path in {"/index" "/index.html"}` -> Static URL `https://www.agiletrademarkfiling.com/` (`301`).
  2. **Strip `.html` (`301` Dynamic):** Filter `lower(http.request.uri.path.extension) eq "html"` -> Dynamic expression `concat("https://www.agiletrademarkfiling.com", substring(http.request.uri.path, 0, -5))` (`301`).
  3. **Strip trailing slash (`301` Dynamic):** Filter `http.request.uri.path ne "/" and ends_with(http.request.uri.path, "/")` -> Dynamic expression `concat("https://www.agiletrademarkfiling.com", substring(http.request.uri.path, 0, -1))` (`301`).
  4. Do **not** click "Validate Fix" on `Page with redirect` for non-www/HTTP URLs — 301 redirects for legacy variants are permanent and intentional.
* **The Real Growth Opportunity:** Continue expanding topical depth, E-E-A-T (`ProfilePage` / `Person` / `WebSite` / `SpeakableSpecification`), `llms.txt` + `llms-full.txt` citations, and clean `noindex` separation on utility policy pages.

---

## 2. Completed SEO Activities (Sprint 1 — Nov 13, 2026)

### Activity 1: Google Business Profile & Review Schema Synchronization (Priority #1)
* **Status:** COMPLETED across all HTML pages.
* **Technical Implementation:**
  * Injected `aggregateRating` into `@type: LegalService` (#firm) across all canonical service pages (removed from `noindex` legal policy pages on Dec 3, 2026):
    * `ratingValue: "4.9"`
    * `reviewCount: "49"`
    * `priceRange: "₹₹"`
    * Exact business name match: `"Agile Legal Solutions - Trademark & Patent Attorney"`
  * Injected visible trust badge in heroes: `★★★★★ 4.9 / 5.0 • 49 Google Reviews` with direct link to Google Maps listing.
  * Updated all footer citation texts from outdated "43 reviews" to "49 reviews (as of December 2026)".

### Activity 2: Keyword Cannibalization Resolution (Priority #2)
* **Status:** COMPLETED.
* **Separated Search Intent:**
  * **Homepage (`/`):** Firm brand identity & central IP authority hub.
  * **`/trademark-registration-delhi`:** Commercial filing, Form TM-A process, statutory fees (₹4,500 / ₹9,000), documents.
  * **`/trademark-lawyer-delhi`:** Hearings, opposition advocacy, and litigation before Dwarka Registry & Delhi High Court.
  * **`/ipr-law-firm-delhi`:** Full-spectrum corporate IP (Patents, Copyrights, Designs, IP audits).
  * **`/trademark-lawyer-rohini`:** Hyper-local Rohini chamber practice (Sector 11, G3S Mall, Sector 16, Pitampura, NSP).

### Activity 3: Objection Page Deepening (Priority #3)
* **Status:** COMPLETED on `/trademark-objection-reply`.
* **Additions:**
  * Section 9(1) Proviso & Acquired Distinctiveness defense (Rule 25 user evidence affidavits, CA turnover certificates).
  * Section 11(1) Anti-Dissection doctrine & phonetic/visual comparison tests (Delhi High Court precedents).
  * Contextual link to hearing guide for unresolved objections.

### Activity 4: High-Traffic Competitor Pages Added (Priority #4 — Batch 1)
* **Status:** COMPLETED.
* **New Page A:** `/trademark-hearing-delhi` (Dwarka Registry show-cause hearing procedure, Cisco Webex, Form TM-M).
* **New Page B:** `/trademark-class-35-delhi` (Retail, wholesale trading, e-commerce, and commercial services).
* **Integration:** Added to `sitemap.xml`, `llms.txt`, `llm.txt`, and footer links across all pages.

### Activity 5: Technical Redirect Chain Elimination (Priority #5)
* **Status:** COMPLETED in `.htaccess`.
* **Fix:** Added direct single-hop trailing slash stripping (`RewriteCond %{REQUEST_URI} ^/(.+)/$` -> `/%1 [R=301,L]`) to prevent multi-hop redirect loops.

### Activity 6: Week 1 Content Publishing
* **Status:** COMPLETED.
* **New Page 1:** `/trademark-status-guide` (Status translation guide: Objected, Formalities Chk Fail, Opposed, Advertised bef acc).
* **New Page 2:** `/trademark-class-25-delhi` (Clothing, readymade garments, footwear, Gandhi Nagar/Chandni Chowk apparel market guide).
* **Integration:** Added to `sitemap.xml`, `llms.txt`, `llm.txt`, `CANONICAL_PAGES`, and footer across all files.

### Activity 7: Week 2 Content Publishing
* **Status:** COMPLETED.
* **New Page 3:** `/trademark-opposition-delhi` (Adversarial proceedings: Form TM-O, 2-month counter-statement, Rule 45/46 evidence affidavits, Dwarka Registry hearing defense).
* **New Page 4:** `/trademark-class-42-delhi` (Software, SaaS, cloud platforms, cybersecurity, IT startups in Delhi NCR/Gurugram/Noida, Class 42 vs Class 9 vs Class 35 distinction).
* **Integration:** Added to `sitemap.xml`, `llms.txt`, `llm.txt`, `CANONICAL_PAGES`, and footer across all 18 files.

### Activity 8: Week 3 Content Publishing
* **Status:** COMPLETED.
* **New Page 5:** `/trademark-class-5-delhi` (Pharmaceuticals, Ayurvedic medicines, nutraceuticals, Bhagirath Palace wholesale market context, Cadila Supreme Court deceptive similarity test, WHO INN Section 13 defense).
* **New Page 6:** `/trademark-renewal-delhi` (10-year brand renewal under Form TM-R, statutory 6-month surcharge grace period, Section 25(4) restoration proceedings, mandatory O-3 notice defense before Trade Marks Registry Dwarka).
* **Integration:** Added to `sitemap.xml`, `llms.txt`, `llm.txt`, `CANONICAL_PAGES`, and footer across all 20 files.

### Activity 9: Week 4 Content Publishing
* **Status:** COMPLETED.
* **New Page 7:** `/trademark-class-43-delhi` (Restaurants, cafes, cloud kitchens, Zomato/Swiggy copycat protection, FSSAI vs TM distinction, multi-class strategy across Classes 43, 29, 30, 32 & 35, Delhi NCR hospitality hubs).
* **New Page 8:** `/trademark-assignment-delhi` (Trademark assignment with/without goodwill under Sections 37–45, Form TM-P recordal, Section 42 6-month journal advertisement rule, Assignment Deed stamp duty, Registered User licensing comparison).
* **Integration:** Added to `sitemap.xml`, `llms.txt`, `llm.txt`, `CANONICAL_PAGES`, and footer across all 22 HTML files.

### Activity 10: Week 5 Content Publishing
* **Status:** COMPLETED (Dec 8, 2026).
* **New Page 9:** `/copyright-registration-delhi` (Copyright Act 1957 Form XIV filing, Section 45(1) Proviso & Rule 70(5) logo copyright NOC via Form TM-C under Rule 24(3), software source code under Section 2(o), Section 19 freelancer assignment/NOC, official ₹500 / ₹2,000 / ₹9,000 fee schedule, mandatory 30-day Rule 70(9) waiting period, Copyright vs Trademark vs Design comparison).
* **New Page 10:** `/trademark-class-9-delhi` (Electronics, electrical apparatus, EV chargers, CCTV, mobile apps & downloadable software, Class 9 vs Class 42 vs Class 35 vs Class 11 matrix, Delhi NCR hubs — Nehru Place, Bhagirath Palace, Karol Bagh/Gaffar Market, Okhla/Noida/Gurugram, Amazon Brand Registry & App Store enforcement).
* **Integration:** Added to `sitemap.xml`, `llms.txt`, `llm.txt`, `llms-full.txt`, `CANONICAL_PAGES` in `scripts/check-site.py`, contextual internal links on `/`, `/ipr-law-firm-delhi`, and `/trademark-class-42-delhi`, and footer across all 24 HTML files.

### Activity 11: Week 6 Content Publishing, Review Sync (54) & SERP Favicon Fix
* **Status:** COMPLETED (Dec 17, 2026).
* **New Page 11:** `/trademark-rectification-delhi` (Sections 47 & 57 cancellation/removal for 5-year non-use or bad-faith registration, Form TM-O Rs 2,700 fee, "person aggrieved" locus standi, Dwarka Registry & Delhi High Court IPD jurisdiction, Section 124 invalidity plea).
* **New Page 12:** `/trademark-litigation-delhi` (Section 29 infringement vs Section 27(2) passing off, Delhi Commercial Courts & High Court IPD jurisdiction under Section 134(2), Order XXXIX Rules 1 & 2 ex-parte injunctions, Local Commissioner Anton Piller raids, John Doe orders, Section 12A mediation exception, Sections 103–104 criminal raids).
* **Google SERP Favicon Fix:** Generated `/favicon.ico` (16/32/48), `/images/favicon-48x48.png`, `/images/favicon-96x96.png`, `/images/favicon-192x192.png`, and `/images/apple-touch-icon.png` (180x180) from `/favicon.svg` and updated `<head>` icon tags across all 26 HTML files.
* **GBP Review Sync:** Updated `reviewCount` and visible trust badges from 51 to **54** (4.9 ★) across all 26 HTML files, `llms.txt`, `llm.txt`, `llms-full.txt`, `js/chat-widget.js`, and `cloud-function/index.js`.
* **Integration:** Added both pages to `sitemap.xml`, `llms.txt`, `llm.txt`, `llms-full.txt`, `CANONICAL_PAGES`, homepage IP Litigation card, and footer across all 26 HTML files.

---

## 3. The 6-Week Publishing Calendar (2 Pages / Week)

To match competitor topical authority and dominate both Google Search and Generative AI (ChatGPT, Perplexity, Gemini), pages are published at a cadence of **2 pages per week**, prioritized by search volume and commercial intent.

```
┌────────┬──────────────────────────────────┬────────────────────────────────────────────────────────┬─────────────┐
│ Week   │ Target Pages                     │ Strategic Focus & Search Queries                       │ Status      │
├────────┼──────────────────────────────────┼────────────────────────────────────────────────────────┼─────────────┤
│ Week 1 │ 1. /trademark-status-guide       │ High-volume top-of-funnel queries: "objected",         │ COMPLETED   │
│        │ 2. /trademark-class-25-delhi     │ "vienna codification", plus Delhi's garment industry   │             │
├────────┼──────────────────────────────────┼────────────────────────────────────────────────────────┼─────────────┤
│ Week 2 │ 3. /trademark-opposition-delhi   │ High-ticket adversarial litigation: Form TM-O defense  │ COMPLETED   │
│        │ 4. /trademark-class-42-delhi     │ Software, SaaS, IT startups in Delhi NCR / Gurugram    │             │
├────────┼──────────────────────────────────┼────────────────────────────────────────────────────────┼─────────────┤
│ Week 3 │ 5. /trademark-class-5-delhi      │ Pharmaceuticals & Ayurvedic similarity defense         │ COMPLETED   │
│        │ 6. /trademark-renewal-delhi      │ 10-year recurring renewal fees & restoration           │             │
├────────┼──────────────────────────────────┼────────────────────────────────────────────────────────┼─────────────┤
│ Week 4 │ 7. /trademark-class-43-delhi     │ Restaurants, cafes & cloud kitchens across Delhi NCR   │ COMPLETED   │
│        │ 8. /trademark-assignment-delhi   │ Brand sales, licensing, mergers & transfers (Form TM-P)│             │
├────────┼──────────────────────────────────┼────────────────────────────────────────────────────────┼─────────────┤
│ Week 5 │ 9. /copyright-registration-delhi │ Logo copyright NOC (Sec 45 Form TM-C) & artistic works │ COMPLETED   │
│        │ 10. /trademark-class-9-delhi     │ Electronics, electrical devices, mobile apps           │             │
├────────┼──────────────────────────────────┼────────────────────────────────────────────────────────┼─────────────┤
│ Week 6 │ 11. /trademark-rectification-delhi│ Removing dead/abandoned marks from the Register       │ COMPLETED   │
│        │ 12. /trademark-litigation-delhi  │ Infringement, passing off, Delhi High Court IPD suits  │ COMPLETED   │
└────────┴──────────────────────────────────┴────────────────────────────────────────────────────────┴─────────────┘
```

---

## 4. Technical Standards Checklist (For Every New Page)

Every page created must adhere to the standard library test suite (`scripts/check-site.py`):
1. **URL Structure:** Clean extensionless URLs only (e.g., `/trademark-status-guide`, never `.html`).
2. **Canonical Tag:** `<link rel="canonical" href="https://www.agiletrademarkfiling.com/<slug>">`.
3. **Title Tag:** Exactly `<= 60 characters`.
4. **Meta Description:** Exactly `<= 155 characters`.
5. **Headings:** Exactly one `<h1>` per page.
6. **Schema (JSON-LD):**
   * `@type: LegalService` with exact `#firm` ID, name, and `aggregateRating` (4.9 / 54 reviews).
   * `@type: BreadcrumbList`
   * `@type: FAQPage` with **100% word-for-word parity** between JSON-LD and visible HTML.
7. **No Placeholders:** Zero leftover `[TODO`, `[CONFIRM`, `[Month Year]` strings.
8. **Ecosystem Updates:**
   * Add to `sitemap.xml` with current timestamp.
   * Add to `llms.txt` and `llm.txt`.
   * Add to `CANONICAL_PAGES` in `scripts/check-site.py`.
   * Add to footer "Services" column across all HTML pages.

