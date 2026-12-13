# Rubber City Schools

Static site for [rubbercityschools.org](https://rubbercityschools.org/): Akron neighbors speaking up for our public schools.

## Pages

- `/` home hub: purpose, campaigns, Akron Public Schools facts, meetings
- `/closures/` campaign page and letter builder for the proposed APS school closures
- `/board/` Akron Board of Education guide
- `/lifewise/` LifeWise and released-time campaign page
- `/statehouse/` state policy campaign page (vouchers, school funding, SB 311)
- `/contact/` contact form (Cloudflare Turnstile + Google Apps Script on radkitten@gmail.com)

## Page defaults

Every page gets:

- The sticky site header (`.sitebar`): logo plus Campaigns, School board, APS facts, Meetings, About, Contact. Mark the current section with `aria-current`. Copy the markup, CSS and the small scroll-shadow script from any existing page.
- A breadcrumb (`.crumbs`) above the H1 on every page except home, e.g. Home › Campaigns › [campaign name]. Campaign pages sit under Campaigns.
- A matching `BreadcrumbList` in the page's JSON-LD.
- `html{scroll-padding-top:84px}` so jump links don't land under the header.

## Other files

- `robots.txt`, `sitemap.xml`, `llms.txt` for search engines and AI crawlers
- `.htaccess` forces HTTPS and the bare domain on Hostinger
- `og-image.png`, `closures/og-image.png` link preview images
- `favicon.svg`

## Deploying

Pushes to `main` deploy to Hostinger through its Git auto-deployment webhook. No build step: every page is plain HTML.

Not affiliated with Akron Public Schools, the City of Akron, or any campaign.
