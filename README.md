# CalcPercent

Free online percentage calculators — static site deployed on Vercel at https://calcpercentage.vercel.app.

## Pages
- `/` — percentage calculator (X% of Y, X is what % of Y, % change, increase/decrease)
- `/percentage-increase-calculator`, `/percentage-decrease-calculator`, `/percentage-change-calculator`, `/percentage-difference-calculator`, `/percent-error-calculator`
- `/discount-calculator` — percent off / discount / GST
- `/how-to-calculate-percentage` — guide and formula reference
- `/about`, `/contact`, `/privacy-policy`

Each page is a self-contained HTML file (no build step). Removed URLs are 301-redirected in `vercel.json`; keep `sitemap.xml` in sync when adding or removing pages.
