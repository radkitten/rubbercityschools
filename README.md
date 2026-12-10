# Rubber City Schools

Static site for [rubbercityschools.org](https://rubbercityschools.org/): Akron neighbors speaking up for our public schools.

## Pages

- `/` home hub: purpose, campaigns, Akron Public Schools facts, meetings
- `/closures/` campaign page and letter builder for the proposed APS school closures
- `/board/` Akron Board of Education guide

## Other files

- `robots.txt`, `sitemap.xml`, `llms.txt` for search engines and AI crawlers
- `.htaccess` forces HTTPS and the bare domain on Hostinger
- `og-image.png`, `closures/og-image.png` link preview images
- `favicon.svg`

## Deploying

Pushes to `main` deploy to Hostinger through its Git auto-deployment webhook. No build step: every page is plain HTML.

Not affiliated with Akron Public Schools, the City of Akron, or any campaign.
