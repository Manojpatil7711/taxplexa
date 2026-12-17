# Taxplexa Cloudflare Preview QA

This branch is isolated from `main` and the live Netlify site.

## Preview checks
- Confirm `/`, `/hi/`, and `/mr/` load.
- Confirm the search field filters the seven tool links in each language.
- Confirm all calculator routes load and browser JavaScript has no runtime errors.
- Income Tax: test 2015/16 through 2026/27, including the £100,000 Personal Allowance taper and £125,140 additional-rate threshold.
- SDLT: test purchase dates around 8 July 2020, 1 July 2021, 1 October 2021, 23 September 2022, 31 October 2024, and 1 April 2025; test first-time buyer and additional-property cases.
- Verify canonical URLs remain on `https://taxplexa.netlify.app/` until an approved domain migration.
- Validate `robots.txt`, sitemap index, all three language sitemaps, and hreflang alternates.

## Deployment safety
- Cloudflare Pages project: `taxplexa-preview`.
- Production branch: `main`.
- Production deployments: disabled.
- Preview deployments: enabled for branches.
- Preview-only `_headers` includes `X-Robots-Tag: noindex, nofollow` to keep this preview out of Google.
- Remove that preview-only noindex rule before any approved production release.
- Do not attach the live custom domain or change DNS during preview testing.
- Do not merge this branch until visual, functional, SEO and URL checks pass.

## Latest audit — 16 November 2026
- Confirmed the seven English calculator pages load the shared `/assets/app.js?v=20261116-3` script and call their expected calculator functions.
- Validated the Hindi and Marathi FAQPage JSON-LD for SDLT, VAT and GST as valid JSON, with localized questions matching the visible FAQ headings. Added the matching `inLanguage` values.
- Expanded the SDLT purchase-date minimum to 1 January 2015 in all three languages and aligned the shared JavaScript validation message.
- Checked the sitemap index, all three language sitemaps, robots.txt sitemap reference, canonical host and hreflang alternates. Updated Hindi and Marathi VAT/GST sitemap lastmod dates after the FAQ edits.
- Reviewed SDLT boundary calculations for the 2020 holiday, July/October 2021 changes, September 2022 thresholds, 31 October 2024 surcharge change and 1 April 2025 thresholds.
- Added a localized SDLT FAQ and matching structured-data entry explaining the 31 October 2024 transitional rule for contracts exchanged before the change; verified the visible FAQ order matches the JSON-LD order.
- Cloudflare preview build for the latest branch commit completed successfully. Preview remains noindex; no custom domain or production DNS changes were made.

## Still pending
- Visual and interactive browser QA on mobile and desktop. The preview deployment is available, but automated page rendering was not accessible from this session. Do not mark this item complete until the pages and calculator interactions have been visually checked.

## Browser functional QA — 19 November 2026
- Ran browser interaction checks on all seven calculators in English, Hindi and Marathi (21 page/language cases). Each page loaded with HTTP 200, its calculator action ran, and a non-empty result appeared. The invoice generator was tested by adding a sample service at 100 and creating the invoice preview.
- No browser JavaScript page errors were reported during the 21 calculator checks.
- Confirmed `/`, `/hi/` and `/mr/` load and each lists seven tools.
- Confirmed GST search filters each language's home-page cards to one result; an unmatched query hides all cards and shows the localized no-results message; clearing search restores all seven cards.
- Checked the Marathi home page at a 390 × 844 mobile viewport; document width matched viewport width (390 px), with no horizontal overflow.
- Search filtering was corrected in `assets/search.js` and the latest preview build completed successfully on commit `5790988423e03bf51ccd106c886858fe4460bd76`.

## Remaining before production
- Visual review of desktop and mobile screenshots is still pending.
- Confirm the final canonical host and update canonical, hreflang, Open Graph and sitemap URLs together. Current pages intentionally retain the Netlify canonical host to protect the existing indexed URLs until the host decision is finalized.
- Remove the preview-only `X-Robots-Tag: noindex, nofollow` rule before production.
- Production deployments remain disabled and the production branch remains `main`. Do not switch the live domain or DNS until the final host/canonical decision is confirmed.

## Production deployment — 19 November 2026
- Cloudflare Pages project renamed to `taxplexa`; production branch is `cloudflare-production-ready`.
- Production deployments are enabled for GitHub pushes. Preview deployments remain enabled for other branches.
- Production deployment `55b2827b-f07f-4205-b5d9-24fc4886ad84` completed successfully from commit `a49fc98e6f1874bad1ad2fa7d0d9d986278d1784`.
- Stable production URL: `https://taxplexa-preview.pages.dev`.
- Re-tested all seven English calculators on Production; each returned a result. Re-tested all three language home pages and GST search filtering; all passed. No JavaScript page errors. Mobile Marathi home page at 390 px had no horizontal overflow.
- The production `_headers` file no longer contains the preview-only noindex rule. The preview branch retains noindex.
- Current canonical, hreflang and sitemap hosts remain `https://taxplexa.netlify.app` to avoid an unapproved SEO host change. No custom domain is attached to this Cloudflare account yet.
- Netlify remains live as backup; no Netlify deployment or DNS changes were made.

## Remaining
- Choose/connect the final custom domain (if available) and then update canonical, hreflang, Open Graph and sitemap URLs as one coordinated SEO migration.
- Visual screenshot review on desktop and mobile remains pending.

## Cloudflare production deployment QA — 19 November 2026
- Cloudflare Pages project `taxplexa` is connected to GitHub repository `Manojpatil7711/taxplexa` with production branch `cloudflare-production-ready`; production deployments are enabled.
- Production deployment `55b2827b-f07f-4205-b5d9-24fc4886ad84` completed successfully from commit `a49fc98e6f1874bad1ad2fa7d0d9d986278d1784` after removing the preview-only `X-Robots-Tag: noindex, nofollow` header.
- Browser checks against `https://taxplexa-preview.pages.dev`: English, Hindi and Marathi home pages returned HTTP 200 and each showed seven calculator cards.
- All 21 calculator page/language combinations (7 calculators × 3 languages) loaded, ran their calculator action and produced non-empty output. No JavaScript page errors were reported. Invoice generator was tested with a sample service priced at 100.
- Search query `GST` filtered each language home page to one visible card.
- Mobile viewport checks at 390 px width for all three home pages showed no horizontal overflow (document width remained 390 px).
- Canonical and hreflang still intentionally point to `https://taxplexa.netlify.app/` to preserve the existing indexed URL host. Sitemap/robots host migration is not complete; the live production host remains the Pages subdomain until a verified custom domain is attached and canonical migration is planned.
- Netlify site remains untouched as backup. No DNS records or custom domains were changed.

## Remaining before full domain migration
- Confirm an owned custom domain to use as the final canonical host (the current known public host is the Netlify subdomain).
- Then attach the domain to Cloudflare Pages, update canonical, hreflang, Open Graph, robots and all sitemap URLs together, verify redirects, and submit the updated sitemap in Search Console.


## Cloudflare clean-URL SEO correction — 18 December 2026
- A fresh crawl of the Pages hostname confirmed that requests ending in `.html` receive HTTP 308 redirects to the same path without the extension, while the extensionless destination returns HTTP 200.
- Updated page canonical URLs, Open Graph URLs, hreflang alternates, internal navigation/search links, and all three language sitemaps to use the final extensionless URLs.
- Kept the homepage routes `/`, `/hi/`, and `/mr/` unchanged.
- A fresh crawl and Google Search Console URL inspection are still required after deployment.
