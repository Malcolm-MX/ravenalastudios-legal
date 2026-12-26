# From Nothing: hosted legal pages

This folder is a small static website: the Privacy Policy, the Terms of Use and
the Support page, plus a home page. The stores need these at public web
addresses. The pages are **generated** from the same data the game shows, so the
app and the website always say the same thing.

| File | What it is | Made from |
| --- | --- | --- |
| `index.html` | Home: About, links to the other pages, open-source credits | `legal/about.md` |
| `privacy.html` | Privacy Policy | `legal/privacy.md` |
| `terms.html` | Terms of Use | `legal/terms.md` |
| `support.html` | Contact and common questions | `legal/contact.md` |

The pages use no external fonts, scripts, images, cookies or trackers: just HTML
and one inline stylesheet.

## Changing the text

1. Edit the draft in `legal/*.md`, or a value in `constants/legal/config.ts`
   (developer, email, effective date and so on).
2. `npm run legal:data` (only after editing a `.md`): updates the game's copy.
3. `npm run legal:site`: rewrites the four pages here.
4. `npm run check`: a test fails if the game's copy or these pages fell behind.

**Set `CONTACT_EMAIL` before you publish.** Until then the pages say "the
support email on our App Store or Google Play page" instead of an address.

## Publishing free with GitHub Pages

Use a **separate, public** repository that holds only these files. Do not turn
on Pages for the game's own repository: that would make the game's code public.

1. On GitHub, create a new **public** repository, for example `from-nothing-legal`.
   Leave it empty.
2. Copy **only** the contents of this folder (`index.html`, `privacy.html`,
   `terms.html`, `support.html`, and this README if you like) into the new
   repository's top level, then commit and push.
3. In the new repository: **Settings → Pages → Build and deployment → Source:
   Deploy from a branch**, branch **main**, folder **/ (root)**, then **Save**.
4. After a minute or two the site is live at
   `https://<your-github-name>.github.io/from-nothing-legal/`.
   Open each page once to check it.

To update the site later: regenerate here (`npm run legal:site`), copy the four
files over the old ones in the public repository, then commit and push.

## The addresses to paste

With the example repository name above, the addresses are:

| Value | Address |
| --- | --- |
| Privacy | `https://<your-github-name>.github.io/from-nothing-legal/privacy.html` |
| Terms | `https://<your-github-name>.github.io/from-nothing-legal/terms.html` |
| Support | `https://<your-github-name>.github.io/from-nothing-legal/support.html` |
| Home (marketing) | `https://<your-github-name>.github.io/from-nothing-legal/` |

**In the game:** put them in `constants/legal/config.ts` (`PRIVACY_URL`,
`TERMS_URL`, `SUPPORT_URL`). Each legal screen then shows a "Read this page
online" link, and the Contact screen shows "Open the support page".
`npm run release:check` stops listing them.

**Google Play Console:**
- Policy → App content → **Privacy policy**: the Privacy address.
- Grow → Store presence → Store settings → **Store listing contact details**:
  your support email (required) and the Home address as the website (optional).

**App Store Connect:**
- App Privacy → **Privacy Policy URL**: the Privacy address.
- The version page → **Support URL** (required): the Support address.
  **Marketing URL** (optional): the Home address.
- Apple's standard licence agreement covers most apps. To use these Terms
  instead, App Information → License Agreement → Edit, and point to or paste the
  Terms. Optional; ask a lawyer if unsure.

The privacy and data answers for the store forms are drafted in
`docs/store-privacy-answers.md`.
