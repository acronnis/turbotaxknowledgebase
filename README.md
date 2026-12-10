# TurboTax Knowledge Base — Mintlify project

This repository is a starter Mintlify documentation site built from the 278 entries supplied in the keyword TXT file.

## Included
- `docs.json`: Mintlify configuration, navigation, branding, and Bing Webmaster verification metatag.
- `index.mdx`: Homepage titled **Independent TurboTax Knowledge Base**.
- 278 numbered MDX guide pages across nine categories.
- `keyword-title-url-list.csv`: Original entry, rewritten SEO title, category, URL path, and MDX file mapping.
- About, Contact, Disclaimer, Privacy Policy, and Terms pages.

## Categories
1. Downloading
2. Installing
3. Activating
4. Previously Purchased
5. Account & Login
6. License Codes & Product Keys
7. Software Interface
8. Find Purchases & Downloads
9. Errors & Troubleshooting

## Preview locally
1. Create or open a GitHub repository.
2. Upload the contents of this folder to the repository root.
3. Install the Mintlify CLI according to the current Mintlify documentation.
4. Run `mint dev` from the repository root to preview the site locally.
5. Connect the repository to your Mintlify project and deploy using Mintlify's current dashboard instructions.

## Important editorial note
The 278 MDX pages are structured starter guides, not 278 fully researched, publication-ready long-form articles. Review each page against the current product edition, tax year, region, and purchase method before publishing. Do not promise a specific activation or download flow unless it has been verified for that product.

The supplied Bing verification token is stored in `docs.json` under `seo.metatags` as `msvalidate.01`, following Mintlify's custom meta tag configuration. After deployment, verify the actual domain in Bing Webmaster Tools.

Mintlify automatically handles sitemap and robots.txt generation for hosted documentation sites. Review the deployed result and submit the generated sitemap in Bing Webmaster Tools.

## Independent-site identity
TurboTax is a product of Intuit Inc. This website is an independent informational resource and is not affiliated with, sponsored by, or endorsed by Intuit Inc. Do not use Intuit logos or imply official support status.

## Before launch
- Replace any placeholder contact details with a monitored contact channel.
- Review and complete the Privacy Policy to match the analytics, cookies, forms, and hosting services actually enabled.
- Confirm your domain, branding, footer links, and legal pages.
- Test navigation, mobile layout, page titles, and all article links.
