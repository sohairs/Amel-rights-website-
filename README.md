# Amel for Human Rights and Justice — Website

Bilingual (English / Arabic, with full RTL support) one-page website for
**Amel for Human Rights and Justice** (أمل لحقوق الإنسان والعدالة).

## What's in this folder

| File | Purpose |
|---|---|
| `index.html` | The entire site (self-contained — all images are embedded, no external files needed for the page itself) |
| `404.html` | Custom "page not found" page |
| `favicon.ico`, `favicon-16x16.png`, `favicon-32x32.png` | Browser tab icons |
| `apple-touch-icon.png` | iOS home-screen icon |
| `android-chrome-192x192.png`, `android-chrome-512x512.png` | Android / PWA icons |
| `site.webmanifest` | Icon manifest referenced by browsers |
| `og-image.jpg` | Preview image shown when the link is shared on social media / WhatsApp |
| `robots.txt` | Tells search engines the site is open to indexing |
| `sitemap.xml` | Sitemap for search engines |
| `CNAME` | Custom domain file for GitHub Pages (set to `amelhrights.org`) |

## Deploying with GitHub Pages

1. Create a new GitHub repository (e.g. `amel-website`).
2. Upload **all files in this folder** to the root of that repository (not inside a subfolder).
3. In the repository, go to **Settings → Pages**.
4. Under **Source**, select the branch (usually `main`) and folder `/ (root)`, then **Save**.
5. Under **Custom domain**, enter `amelhrights.org` and save — this matches the `CNAME` file already included.
6. At your domain registrar, point `amelhrights.org` to GitHub Pages:
   - Add an **A record** for the root domain to GitHub's IPs:
     `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - Or, if using a `www` subdomain, add a **CNAME record** pointing to `<your-github-username>.github.io`
7. Wait for DNS to propagate (can take a few hours), then check **Settings → Pages** — GitHub will confirm the domain is verified and issue an HTTPS certificate automatically. Enable **Enforce HTTPS** once available.
8. Once live, go to [Google Search Console](https://search.google.com/search-console), add the property, and submit `https://amelhrights.org/sitemap.xml` for indexing.

## Before you make the repository public

- [ ] **Confirm photo consent** for everyone identifiable in the field photos (Sudan and Kampala sessions) before this goes live publicly.
- [ ] Double-check the contact email (`amel@amelhrights.org`) and phone number are current.
- [ ] Test the contact form on a real phone and desktop — it opens the visitor's email app with the message pre-filled.
- [ ] If you'd like form submissions to arrive without opening an email app, consider connecting a form service (e.g. Formspree, Netlify Forms) instead of the current mailto-based form.

## Updating content later

Everything — text, both languages, and images — lives inside `index.html`. Arabic and English text
pairs are stored as `data-en="..."` / `data-ar="..."` attributes right next to each other in the code,
so text can be found and edited directly without touching the design.
