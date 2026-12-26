# PageSpeed Optimization

**PageSpeed Insights | Website Performance | Case Study**

[![🌐 View Live Site](https://img.shields.io/badge/🌐_View_Live_Site-03a6a5)](https://benchlineanalytics.com)

A real performance optimization case study on benchlineanalytics.com, a custom WordPress theme on shared hosting. Every number in this repo is a fresh PageSpeed Insights / Lighthouse run captured during actual site work, not a projected or cherry-picked estimate. Mobile Performance moved 63 -> 77 and Desktop Performance moved 51 -> 97 across four concrete, root-caused fixes.

---

# Project Overview

Most PageSpeed advice stops at generic checklists (compress images, minify CSS). This case study documents what actually moved the needle on one real, live site: a corrupted deploy zip driving desktop TBT to 2.8 seconds, an image pipeline decision made after evaluating and rejecting two paid alternatives, an A/B test of three cookie-banner display styles run on real PageSpeed data instead of visual preference, and an accessibility regression traced to its actual root cause and fixed.

[![📋 Full Optimization Log](https://img.shields.io/badge/📋_Full_Optimization_Log-05467c)](Optimization_Log.md)

---

# What's Inside

1️⃣ **Baseline audit:** Mobile Performance 63, Desktop Performance 51, with desktop's score traced to a single root cause: a theme zip corrupted by PowerShell's `Compress-Archive` embedding backslash paths.

2️⃣ **Theme zip rebuild:** Switched the deploy pipeline to .NET's `ZipArchive` (forward-slash paths). Desktop Performance 51 → 97, Total Blocking Time 2,860ms → 30ms.

3️⃣ **Image pipeline decision:** Evaluated and rejected two paid/cloud image-optimization options in favor of EWWW Image Optimizer in local mode, keeping images served dynamically. Mobile Performance 63 → 76-77.

4️⃣ **Cookie banner A/B test:** Measured all three CookieAdmin display styles (Popup, Box, Footer) with real back-to-back PageSpeed runs rather than picking on preference. Box style won at 88 vs Popup's 76-77 and Footer's 74.

5️⃣ **Accessibility regression, root-caused:** The Box banner switch dropped Accessibility 90 → 88. Traced via Lighthouse's failing-elements tables to pre-existing contrast/sizing issues, fixed, and verified live via `getComputedStyle()` on the production page. Accessibility 88 → 93.

---

# Key Metrics

| Metric | Baseline (2026-07-16) | Final (2026-07-29) |
|---|---|---|
| Mobile Performance | 63 | **77** |
| Desktop Performance | 51 | **97** |
| Accessibility (mobile/desktop) | 90 / 91 | 93 / 93 |
| Best Practices | 100 / 100 | 100 / 100 |
| SEO | 100 / 100 | 100 / 100 |

---

# Weekly Tracking

Ongoing PSI snapshots captured weekly, separate from the fixed-point case study above. Real fluctuations get logged here, not smoothed over -- including regressions.

**Goal, tied to the FreelanceFlow relaunch:** Mobile Performance 85+ by Pre-Launch, 90+ sustained by Post-Launch (currently 63). See `FreelanceFlow-App/docs/metrics-goals.md` for the full framework.

| Date | Mobile Perf | Desktop Perf | Accessibility (m/d) | Best Practices | SEO | Notes | Screenshots |
|---|---|---|---|---|---|---|---|
| 2026-08-10 | **64** | 97 | 94 / 95 | 100 / 100 | 100 / 100 | Mobile Performance down from the 77 documented 2026-07-29 -- real ~13-point regression, not yet root-caused. Desktop holds steady. | [Mobile](screenshots/psi-mobile-2026-08-10.png) · [Desktop](screenshots/psi-desktop-2026-08-10.png) |
| 2026-08-10 (fix) | 62 | 97 | 94 | 100 / 100 | 100 / 100 | **Root cause found and fixed same day**: CookieAdmin's Notice Type had reverted from the documented winning "Box" style back to "Popup" -- the full expanded preference panel (613x506px, all 4 cookie categories) was rendering visible on every page load and being measured as the page's LCP element (2,320ms render delay). Switched back to Box + Bottom Right. Confirmed fixed: LCP element is now the real hero image, not the cookie modal; mobile TBT dropped 250ms -> 30ms. Overall mobile Performance score itself stayed noisy (9.8s reported LCP vs ~2.35s of accounted subparts, run-to-run) -- a separate, real measurement-variance issue not yet investigated, distinct from the cookie-banner bug. | [Mobile PSI screenshot not re-captured this pass] |
| 2026-08-12 | 65 | -- | 94 | 100 / 100 | 100 / 100 | **LCP breakdown mystery resolved -- not a site bug.** Same pattern recurred (LCP breakdown subparts: TTFB 60ms + load delay 160ms + load duration 180ms + render delay 1,960ms = 2.36s total, vs. reported LCP of 7.9s). Confirmed via [Lighthouse's own GitHub issue tracker](https://github.com/GoogleChrome/lighthouse/issues/16769) this is documented, expected behavior: the top-line LCP metric is *simulated* (mathematically projected for Slow 4G throttling), while the "LCP breakdown" insight's subparts are *observed* (raw, unthrottled trace timings) -- Lighthouse can't accurately simulate the subparts, so the two numbers are never meant to sum to the same total. This also explains the run-to-run score noise (the throttling simulation model has inherent variance). LCP element correctly remains the real hero image (cookie-banner fix holding). No further action needed on this front. | [Scores](screenshots/psi-mobile-2026-08-12-scores.png) · [LCP breakdown](screenshots/psi-mobile-2026-08-12-lcp-breakdown.png) |
| 2026-08-24 | 63 | 96 | 94 / 94 | 100 / 100 | 100 / 100 | Mobile Performance down 2 points from 65 (8/12), within the documented run-to-run variance range, not a new regression. Real gap is still mobile vs. desktop (63 vs. 96): mobile LCP 8.0s vs. desktop 1.2s, driven by "Improve image delivery" (570 KiB est. savings) and render-blocking requests (1,050ms est. savings) -- neither yet acted on. No real-user (CrUX) field data available for either device; traffic volume is too low. | [Mobile](screenshots/psi-mobile-2026-08-24.png) · [Desktop](screenshots/psi-desktop-2026-08-24.png) |
| 2026-10-11 | 61 | 99 | 94 / 95 | 100 / 100 | 100 / 100 | First pull in 7 weeks. Mobile down 2 from 63 (8/24) and still the real gap: mobile LCP 10.2s (was 8.0s), FCP 4.4s, Speed Index 6.4s. Desktop up 96 -> 99 (LCP 0.8s). "Improve image delivery" now estimates 608 KiB of savings (was 570) and still hasn't been acted on. No CrUX field data on either device. | [Mobile](screenshots/psi-mobile-2026-10-11.png) · [Desktop](screenshots/psi-desktop-2026-10-11.png) |
| 2026-10-19 | 65 | 98 | 94 / 95 | 100 / 100 | 100 / 100 | Mobile up 4 from 61 (10/11), inside the usual run-to-run range, so not a real fix yet. Mobile LCP 10.1s (was 10.2s); FCP improved 4.4s -> 2.7s and Speed Index 6.4s -> 4.4s. Desktop 98 (was 99), LCP 1.1s. **Render-blocking requests now estimate 1,900 ms on mobile (was 1,050 ms on 8/24)**: jQuery plus WooCommerce CSS/JS and the cookie-consent files load on the home page. Image delivery still 570 KiB mobile / 608 KiB desktop, not acted on. No CrUX field data. | [Mobile](screenshots/psi-mobile-2026-10-19.png) · [Desktop](screenshots/psi-desktop-2026-10-19.png) |
| 2026-10-26 | 67 | 95 | 94 / 95 | 100 / 100 | 100 / 100 | Mobile up 2 from 65 (10/19); LCP 10.1s (flat), FCP 2.7s (flat), Speed Index 4.6s (was 4.4s), TBT 120 ms. **Desktop down 98 -> 95**: LCP 1.5s (was 1.1s), TBT 50 ms. **Render-blocking requests now estimate 2,050 ms on mobile (was 1,900 ms on 10/19, 1,050 ms on 8/24)**, still growing. Image delivery still 570 KiB mobile / 608 KiB desktop; unused JavaScript 441 KiB on mobile. No CrUX field data. | [Mobile](screenshots/psi-mobile-2026-10-26.png) · [Desktop](screenshots/psi-desktop-2026-10-26.png) |
| 2026-12-25 | **96** | 100 | 94 / 95 | 100 / 100 | 100 / 100 | First pull in 8 weeks. **Mobile up 67 -> 96, confirmed by a second run a minute later (also 96)**, past the 85+ Pre-Launch goal. Mobile LCP 10.1s -> 2.5s, FCP 2.7s -> 1.8s, Speed Index 4.6s -> 1.8s, TBT 120 ms (flat). Desktop up 95 -> 100 (LCP 0.7s). **Cause not identified**: no speed fix was logged since 10/26, but WordPress and WooCommerce both updated in December. Render-blocking savings 2,050 ms -> 860 ms and unused JavaScript 441 KiB -> 139 KiB on mobile. Image delivery is unchanged at 570 KiB mobile / 608 KiB desktop. No CrUX field data. | [Mobile](screenshots/psi-mobile-2026-12-25.png) · [Desktop](screenshots/psi-desktop-2026-12-25.png) |

**2026-08-10, mobile regression found:**

![Mobile PSI 2026-08-10](screenshots/psi-mobile-2026-08-10.png)

**2026-08-10, desktop holding steady:**

![Desktop PSI 2026-08-10](screenshots/psi-desktop-2026-08-10.png)

**2026-08-12, scores after the fix confirmed holding:**

![Mobile PSI 2026-08-12 Scores](screenshots/psi-mobile-2026-08-12-scores.png)

![Mobile PSI 2026-08-12 LCP Breakdown](screenshots/psi-mobile-2026-08-12-lcp-breakdown.png)

---

# Tools Used

- Google PageSpeed Insights / Lighthouse
- WordPress (custom theme, Namecheap Stellar shared hosting)
- LiteSpeed Cache
- EWWW Image Optimizer (local mode)
- CookieAdmin (consent banner)
- .NET `ZipArchive` (deploy pipeline)

---

# Author

**Sawandi Kirby**

Data Analytics & Business Intelligence
Benchline Analytics - Data intelligence for organizations that mean business.

- GitHub: https://github.com/visualkirby
- LinkedIn: https://linkedin.com/in/sawandi-kirby
- Kaggle: https://kaggle.com/sawandikirby
