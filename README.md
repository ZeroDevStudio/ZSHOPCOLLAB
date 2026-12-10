# ZS XeroShop — Creator Collaboration Landing Page

A responsive, white-and-blue static website inviting creators to apply for a ZS XeroShop collaboration.

## Collaboration offer shown on the page

Selected creators may receive:

1. **One custom website at no cost**, for their own creator brand or an agreed project. This is a one-time, non-transferable benefit. The website's scope, page count, features, revisions, timeline, and handover are agreed in writing before work begins.
2. **A creator-only discount** on one additional ZS XeroShop order. The discount value, eligible work, and expiry are agreed in writing before the creator accepts.

The creator's agreed deliverable is one short-form promotional video introducing ZS XeroShop and its website/business. The content should be genuine and clearly disclose the collaboration benefit. Applications are reviewed and are not automatically approved.

## Contact details already connected

- Email: zshop.webdesign@gmail.com
- TikTok: https://www.tiktok.com/@zshop.zs
- Discord: https://discord.gg/rRwFQy3xDY

## Application form behavior

This is a static site and has no database or backend. The application form validates required fields and prepares an email draft addressed to `zshop.webdesign@gmail.com`. It does not submit or store application data automatically. Applicants must review and send the email themselves.

## Test locally

Open `index.html` in a modern browser. The site uses plain HTML, CSS, and vanilla JavaScript. No package manager or build command is required.

## Deploy with GitHub and Netlify

1. Create a GitHub repository, e.g. `zs-xeroshop-creators`.
2. Upload the **contents** of this folder to the repository root. Keep `index.html` at the top level.
3. In Netlify, import the GitHub repository.
4. Set the base directory to blank, leave the build command blank, and set the publish directory to `.`. The included `netlify.toml` also sets this.
5. Deploy. Future commits to the connected branch will trigger a new deployment.

## Before publishing the collaboration publicly

- Confirm that a parent or legal guardian reviews and approves business arrangements, creator commitments, and any associated permissions where required.
- Decide the actual discount value and eligible service before confirming any individual collaboration. The page intentionally does not promise a percentage that has not yet been decided.
- Approve the website scope in writing: number of pages, features, revisions, delivery date, source-file handover, and who pays for a domain, hosting, or third-party services.
- Agree the platform, video content, post date, account tag, and any links before development begins.
- Do not require positive opinions or guaranteed views. Creators should give their genuine opinion.
- Do not repost, edit, or use a creator's video in paid ads unless separate permission and terms are agreed.
- Update the Open Graph metadata if you later add a custom domain.
- Once deployed, test the page on mobile and desktop and submit a test application to verify the email app opens as expected.

## Transparency note

TikTok's current help guidance says creators posting content that promotes a brand, product, or service in exchange for an incentive must use the content disclosure setting. The page links to TikTok's official guidance. Local rules may also apply.

## Files

```text
index.html          Main creator-collaboration landing page
styles.css          Responsive styling and animations
script.js           Mobile navigation, scroll reveals, application email draft
404.html            Custom not-found page
netlify.toml        Static publish configuration and security headers
robots.txt          Basic crawler instructions
assets/favicon.svg  ZS favicon
```
