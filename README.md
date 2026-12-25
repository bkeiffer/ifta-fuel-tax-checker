# IFTA Quarterly Fuel Tax & Mileage Audit Checker

**Live site:** [maplineops-ifta-checker.pages.dev](https://maplineops-ifta-checker.pages.dev) (Cloudflare Pages)

A free, browser-local **IFTA quarterly fuel tax and mileage audit checker** for owner-operators, small fleets, and the people who prepare their quarterly returns. Drop in an ELD or GPS mileage-by-jurisdiction CSV and a fuel-card receipt CSV, map the columns, and the checker calculates fleet average MPG, then for every state and province: taxable miles, taxable gallons, tax-paid gallons, net taxable or credit gallons, and the estimated net tax due or credit. It also flags audit-risk patterns: fleet or vehicle MPG below 4.0 or above 9.5, miles in a jurisdiction with zero fuel receipts, duplicate receipt dates and amounts, and broken odometer continuity.

No sign-up and no backend. Mileage files, fuel receipts, and results are processed only in your browser and never uploaded.

> **Informational filing-prep worksheet only — not tax or legal advice.** Preloaded diesel rates are a convenience copy of public Q4 2026 figures (IFTA, Inc. matrix marked final Dec 4, 2026; reviewed Dec 24, 2026) and can be edited. Verify every rate against the official IFTA, Inc. quarterly tax rate matrix and your base jurisdiction before filing. Quarterly returns are normally due on the last day of the month after the quarter. January 31, 2027 is a Sunday, so the Q4 2026 return is due Monday, February 1, 2027; confirm with your base jurisdiction. Mapline Ops is not affiliated with IFTA, Inc., any tax agency, Motive, Samsara, WEX, Comdata, EFS, or any ELD or fuel-card provider.

![IFTA Quarterly Fuel Tax Checker](docs/desktop.png)

## Features

- **CSV import:** ELD/GPS mileage by jurisdiction and fuel-card receipts. Comma, semicolon, and tab delimiters are detected, preamble lines above the header are skipped, and a flexible column mapper covers date, vehicle, jurisdiction, miles or kilometres, odometer start/end, gallons or litres, amount, and product. Full state names, codes, and `US-` prefixes are recognized. DEF, reefer, and other non-diesel product rows are skipped when a product column is mapped.
- **Sample fleet:** fictional Red Mesa Freight LLC, Q4 2026, 3 trucks (T-101, T-102, T-103), 12 jurisdictions, 212 mileage rows, 83 fuel receipts. Also downloadable from [`sample/`](sample/).
- **Fleet average MPG:** total miles divided by total tax-paid gallons, rounded half-up to 2 decimals.
- **Jurisdiction worksheet:** taxable miles → taxable gallons (miles ÷ fleet MPG) → tax-paid gallons → net gallons → estimated tax or credit. Kentucky and Virginia surcharge lines apply to taxable gallons and are not reduced by fuel bought there. Ohio and Newfoundland split-rate periods are separate lines.
- **Editable rate table:** state and province diesel rates and surcharges, labeled informational.
- **Audit-risk flags:** MPG outliers, miles with zero fuel receipts, fuel with zero miles, duplicate receipts, odometer gaps, overlaps, and leg mismatches, rows outside the quarter, and undated split-rate rows.
- **Export:** CSV or JSON filing-prep worksheet, unlocked only after a non-tax/non-legal-advice review checkbox. CSV exports neutralize spreadsheet formula injection.
- **Accessible and responsive:** WCAG 2.1 AA contrast, keyboard navigation, visible focus, skip link, and stacked jurisdiction cards on small screens.

![Sample fleet jurisdiction summary](docs/results.png)

![Audit-risk flags on the sample fleet](docs/flags.png)

## Sample result

Red Mesa Freight LLC, Q4 2026: 48,522 miles, 9,545.4 tax-paid gallons, fleet MPG 5.08, estimated net credit −$260.10, 12 jurisdiction lines. Flags: duplicate receipt (T-101, TX, 2026-10-19), 3,713 miles in New Mexico with zero fuel receipts, and a 143-mile odometer gap on T-102.

## Mobile

<img src="docs/mobile.png" alt="IFTA Quarterly Fuel Tax Checker on a mobile phone" width="320">

## Pro Pack

The optional [IFTA Quarterly Audit & Filing Prep Pro Pack](https://whop.com/checkout/ch_aIJDE4dJ99FiOmF/) is a $29 one-time download: reconciliation workbook, audit-readiness checklist, fuel receipt and odometer gap logs, and a standard-library Python batch reconciler. Informational templates only; not tax or legal advice.

## Guides

- [All guides](guides/index.html)
- [IFTA Quarterly Audit Checklist](guides/ifta-quarterly-audit-checklist/index.html)
- [IFTA MPG Gap & Fuel Receipt Reconciliation](guides/ifta-mpg-gap-and-fuel-receipt-reconciliation/index.html)

## Run locally

~~~bash
python3 -m http.server 8000
# open http://localhost:8000
~~~

## Files

~~~
.
├── index.html    # App markup, styles, and logic (single file, no build step)
├── sample/       # Downloadable sample mileage and fuel-card CSVs
├── robots.txt
├── guides/         # Guides hub and 2 SEO guides
├── sitemap.xml
├── docs/         # Screenshots used in this README
├── LICENSE
└── README.md
~~~

## License

[MIT](LICENSE) © 2026 Branden Keiffer / Mapline Ops
