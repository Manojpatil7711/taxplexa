# Taxplexa

Free multilingual tax and finance calculators (English, Hindi and Marathi).

## Cloudflare Pages deployment

- Cloudflare Pages project name: `taxplexa`.
- Public Pages hostname: `https://taxplexa-preview.pages.dev`.
- GitHub repository: `Manojpatil7711/taxplexa`.
- Production branch: `cloudflare-production-ready`; production deployments are enabled.
- The site is a static HTML deployment from the repository root; no build command is required.
- The Netlify hostname remains a backup. The current Cloudflare HTML canonicals, hreflang alternates, Open Graph URLs, robots.txt and sitemap URLs use the Cloudflare Pages hostname.
- Do not change the canonical hostname, custom domain, DNS or redirect strategy without a separately reviewed migration plan. Keep the existing page paths stable.
- Cloudflare Web Analytics is configured for the Pages hostname. The project must be redeployed after analytics configuration changes for the beacon to be injected.

## Calculator scope

- UK Income Tax: historical standard rates for England, Wales and Northern Ireland, tax years 2015/16–2026/27. Income Tax only; National Insurance and personal adjustments are excluded.
- UK SDLT: residential England and Northern Ireland rates by purchase date, 6 April 2015–31 December 2026. Non-resident surcharge, corporate transactions, lease NPV, and some reliefs are excluded and must be checked separately.
- Other calculators: EMI, compound interest, VAT, India GST, invoice generator.

## Official tax references

- HMRC Income Tax rates: https://www.gov.uk/government/statistics/rates-of-income-statistics
- HMRC Income Tax rates and allowances: https://www.gov.uk/government/publications/rates-and-allowances-income-tax/income-tax-rates-and-allowances-current-and-past
- HMRC historical SDLT rates: https://www.gov.uk/government/publications/rates-and-allowances-stamp-duty-land-tax
- HMRC Budget 2026 rates: https://www.gov.uk/government/publications/budget-2026-overview-of-tax-legislation-and-rates-ootlar/annex-a-rates-and-allowances

## Quality assurance

Before publishing any change, test each calculator with known inputs and check language routes, canonical metadata, hreflang links, sitemap URLs, robots.txt, and missing-page handling. Do not mark a calculator or SEO migration complete until the live deployment has been checked.
