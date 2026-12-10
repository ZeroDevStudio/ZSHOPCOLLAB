# ZS XeroShop — Creator Collaboration Landing Page

A responsive, white-and-blue static landing page introducing the ZS XeroShop creator partnership. Creators contact the business directly by composing and sending an email; there is no application form, form backend, or on-site application storage.

## Collaboration offer

Selected creators may receive:

1. **One custom website at no cost**, for their own creator brand or an agreed project. This is a one-time, non-transferable benefit. The website's page count, features, revisions, timeline, and handover are agreed in writing before work begins.
2. **A creator-only discount** on one additional ZS XeroShop order. The discount value, eligible services, and expiry are agreed in writing before the creator accepts.

The agreed creator deliverable is one short-form promotional video introducing ZS XeroShop and showing the website/business. The content should be genuine and clearly disclose the collaboration benefit. Sending an email is an expression of interest, not automatic approval.

## Contact details

- Email: zshop.webdesign@gmail.com
- TikTok: https://www.tiktok.com/@zshop.zs
- Discord: https://discord.gg/rRwFQy3xDY

## Direct email behavior

All collaboration contact buttons use `mailto:` links addressed to `zshop.webdesign@gmail.com`. The main email button adds a suggested subject and a short optional outline (creator name, profile link, content niche, and website idea). The creator writes/reviews their own message and presses Send in their email app. Nothing is posted to a form, submitted to a server, or stored by this static site.

A `mailto:` link depends on the visitor having an email app or browser email handler configured. The email address is also shown as plain text so visitors can copy it and write from any email service.

## Test locally

Open `index.html` in a modern browser. The site uses plain HTML, CSS, and vanilla JavaScript. No package manager or build command is required. Test the mail links on a device with an email handler configured, and verify the email address and recipient.

## Deploy with GitHub Pages or Netlify

1. Upload the contents of this folder to the root of your GitHub repository. Keep `index.html` at the top level.
2. For GitHub Pages, open repository Settings → Pages and choose deployment from the `main` branch and `/ (root)`.
3. For Netlify, import the repository, leave the build command blank, and set the publish directory to `.`. The included `netlify.toml` configures the static publish directory.
4. After deployment, open the site on desktop and mobile and test each email/social link.

## Before confirming a collaboration

- Have a parent or legal guardian review business arrangements, creator commitments, and permissions.
- Decide the actual discount value and eligible service before confirming an individual collaboration. The page intentionally does not promise a percentage that has not been decided.
- Agree the website scope in writing: page count, features, revisions, delivery date, source-file handover, and who pays for a domain, hosting, or third-party services.
- Agree the platform, video content, post date, account tag, and links before development begins.
- Do not require positive opinions or guaranteed views. Creators should give their genuine opinion.
- Do not repost, edit, or use a creator's video in paid ads unless separate permission and terms are agreed.
- If a creator is under 18, a parent or legal guardian must review and approve the collaboration before work or posting begins.

## Transparency note

TikTok's platform guidance says creators promoting a brand, product, or service in exchange for an incentive should use the relevant content disclosure setting. The page links to TikTok's guidance. Local rules may also apply.

## Files

```text
index.html          Main creator-collaboration landing page
styles.css          Responsive styling and animations
script.js           Mobile navigation, scroll progress, reveal animations
404.html            Custom not-found page
netlify.toml        Static publish configuration and security headers
robots.txt          Basic crawler instructions
assets/favicon.svg  ZS favicon
```

## Email button behavior

Email links open Gmail compose in a new browser tab with `zshop.webdesign@gmail.com` pre-filled as the recipient. The visitor must be signed in to Gmail (or sign in when prompted), review the draft, and press **Send**. The site does not send emails automatically or store submissions.
