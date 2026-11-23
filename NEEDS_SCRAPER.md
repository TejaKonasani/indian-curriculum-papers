# NEEDS SCRAPER — Pages Requiring JS Rendering or Advanced Extraction

This file tracks pages where direct PDF download links could NOT be extracted using simple HTTP fetches. These pages require JavaScript rendering (headless browser), forum attachment parsing, or pagination handling to obtain the actual PDF files.

> **Policy:** We do NOT bypass login walls, paywalls, or CAPTCHAs. These entries are for PUBLIC content that is simply JS-rendered or dynamically loaded.

---

## State Board Sites

### Telangana SCERT
- **URL:** `https://tcert.ap.gov.in/` (Telangana SCERT)
- **Issue:** Homepage loads but CCE module download page timed out (curl exit 28). Model papers and blueprints likely require JS navigation.
- **Needed:** Headless browser to navigate to CCE/model papers section; extract direct PDF links for Class 6-9.

### Karnataka DERT
- **URL:** `https://dert.karnataka.gov.in/` (SA2 question paper page returned network error)
- **Issue:** WebFetch returned network error. Karnataka state board SA2 papers likely exist but page is dynamically rendered.
- **Needed:** Retry with headless browser; extract Class 6-9 SA1/SA2 papers.

---

## KVS Regional Sites

### KVS Regional Office — Multiple Regions
- **URLs:**
  - `https://rojaipur.kvs.gov.in/en/practice-question-papers/`
  - `https://rokolkata.kvs.gov.in/en/digital-resources/`
  - `https://kv1maduraidc.kvs.gov.in/` (and other regional sites)
- **Issue:** Pages list only Class X/XII papers. Class 6-9 papers are NOT published on regional KVS sites — they are at individual school level. Downloads sections are JS-rendered tables with no direct links in static HTML.
- **Needed:** Headless browser to render KVS regional site tables; filter for Class 6-9. May need to visit individual KVS school sites.

---

## ICSE Science Papers — Aggregator Sites

### Scribd / Vedantu / Byju's / TopperLearning
- **URLs:** Multiple aggregator links found in search results (e.g. `topperlearning.com`, `vedantu.com`, `byjus.com` ICSE science sample paper pages)
- **Issue:** These pages either:
  1. Require login to download PDFs
  2. Serve PDFs via JS-triggered modal/overlay
  3. Have PDF behind a "download" button that fires an AJAX request
- **Needed:** Headless browser with cookie/session handling for logged-in public samples; or intercept AJAX download calls.

### Selina Concise Textbook PDFs (not question papers)
- **Issue:** Search results returned full textbook PDFs (Selina Concise Physics/Chemistry), not actual school question papers. These are textbooks, not exam papers — excluded from repo per policy.

---

## CBSE Hindi — Classes 6-8

### CBSE Academic SQP Portal
- **URL:** `https://cbseacademic.nic.in/sqp.html`
- **Issue:** CBSE only publishes official SQPs for Class X and Class XII. Classes 6-9 Hindi papers are NOT available on cbseacademic.nic.in.
- **Needed:** Individual CBSE-affiliated school sites (e.g. Delhi DoE, DAV, Kendriya Vidyalaya) must be scraped for Class 6-8 Hindi papers. Delhi DoE site yielded Class 8 Science; Hindi may be on same portal.

### Delhi DoE (Diksha) Portal
- **URL:** `https://doepdf.delhieducation.gov.in/` (and Diksha app)
- **Issue:** Papers available but require navigating category pages; PDFs are on separate CDN.
- **Needed:** Crawl DoE portal for Class 6-8 Hindi subject; extract direct PDF links.

---

## IB MYP Assessment Materials

### IB Official Website
- **URL:** `https://www.ibo.org/programmes/middle-years-programme/assessment-and-evaluation/`
- **Issue:** All MYP assessment materials, specimen papers, and past papers require an IB login (school coordinator access). Public pages return 403.
- **Needed:** Only third-party free resources (Embibe MYP, Tes.com free uploads, teacher blogs) are accessible. Official IB papers remain behind login.

---

## Summary of Gaps

| Category | Status | Next Step |
|----------|--------|-----------|
| Telangana SCERT papers | JS-rendered / timeout | Headless browser retry (state board — deprioritized) |
| Karnataka DERT SA2 papers | Network error | Headless browser retry (state board — deprioritized) |
| KVS Class 6-9 papers | Not on regional sites | Individual school sites |
| ICSE science (Scribd/Vedantu) | Login/JS modal | Headless browser + session |
| CBSE Hindi Class 6-8 | Not on cbseacademic | School-level scraping |
| IB MYP official papers | Login required | Third-party free resources only |

---

*Last updated: 2026-11-23 (PART 0 cleanup — State-Boards removed)*
