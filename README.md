# Prorated Salary & Paycheck Calculator

Zero-dependency, single-file static web calculator for computing prorated salary, partial pay-period gross pay, implied daily and hourly rates, and estimated net take-home pay across semi-monthly, bi-weekly, monthly, and weekly pay schedules.

## Live URL
https://setaylabs.org/prorated-salary-calculator/

## Files
- `index.html` — Self-contained HTML/CSS/JS application with `window.calcEngine`, SVG pay-period diagram, and reference guide.
- `ads.txt` — Authorized Digital Sellers record.
- `robots.txt` — Crawler directives and sitemap reference.
- `sitemap.xml` — W3C XML sitemap.

## Local Verification
```powershell
node .agents/scripts/audit_utility.mjs . --require-calc-engine
node --test .agents/tests/calc.test.mjs
node --test .agents/tests/content.test.mjs
```
