# IronMine Game Studio — ironminegames.com

Static landing page for IronMine Game Studio and its debut title, **Heirs & Embers**.
It's plain HTML and CSS with a little inline JavaScript: no build step and no dependencies.

## Files

| Path | Purpose |
| --- | --- |
| `index.html` | The page: SEO and social meta tags, structured data, all sections, inline JS |
| `privacy.html` | Privacy policy covering the website and the upcoming Android app. It uses the same `styles.css` |
| `styles.css` | All styles. Design tokens are at the top; responsive breakpoints are near the end |
| `app-ads.txt` | AdMob / IAB authorized-sellers file. **Add your publisher ID before launch** |
| `CNAME` | Tells GitHub Pages to serve the site on `ironminegames.com` |
| `robots.txt`, `sitemap.xml` | Search-engine crawling hints |
| `assets/hero-bg.jpg` | Hero background, 2560px (`hero-bg-mobile.jpg` is the 1280px version for phones) |
| `assets/logo-emblem.jpg` | Studio crest, used in About and as a favicon fallback |
| `assets/favicon-32.png`, `assets/apple-touch-icon.png` | Favicons cropped from the crest |
| `assets/og-image.jpg` | 1200×630 social-share card |

## Before going live

- [ ] **Sign-up form:** create a form on [Formspree](https://formspree.io) (or Buttondown) and replace
      `https://formspree.io/f/YOUR_FORM_ID` in `index.html`. Until you do, the form shows a
      "not configured yet" notice instead of submitting.
- [ ] **app-ads.txt:** uncomment the `google.com, pub-…` line and put in your AdMob publisher ID.
- [ ] **Contact email:** replace `contact@ironminegames.com` in the footer if you use a different address.
- [ ] **Privacy policy:** in `privacy.html`, finish every block marked "To be finalized" (form
      provider, AdMob/consent setup, crash-reporting provider, age rating) before the Google Play
      launch. Use `https://ironminegames.com/privacy.html` as the privacy policy URL in the Play Console.
- [ ] When the Play Store listing is live, turn the "Coming to Google Play" badge into a link
      (there's a comment next to it in `index.html`).

## Local testing

Opening `index.html` directly works, but a local server matches production more closely:

```bash
# Python 3
python -m http.server 8000

# or Node
npx serve .
```

Then open <http://localhost:8000>. To check layouts from 320px up to 2560px, use your browser's
device toolbar (Ctrl+Shift+M in Chrome or Firefox DevTools).

## Hosting on GitHub Pages

1. Push this repository to GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
4. Under **Custom domain**, enter `ironminegames.com` (the `CNAME` file already contains it) and save.
5. Once DNS has propagated, tick **Enforce HTTPS**.

Every push to `main` redeploys the site within a minute or two.

## DNS setup

At your domain registrar, create these records for `ironminegames.com`:

**Apex domain (`ironminegames.com`): four `A` records**

| Type | Host | Value |
| --- | --- | --- |
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |

Optional IPv6 (`AAAA`, host `@`): `2606:50c0:8000::153`, `2606:50c0:8001::153`,
`2606:50c0:8002::153`, `2606:50c0:8003::153`

**`www` subdomain**

| Type | Host | Value |
| --- | --- | --- |
| CNAME | www | `<your-github-username>.github.io` |

Then:

- Remove any conflicting records the registrar added by default, such as parking-page `A` records
  or URL forwarding.
- Propagation usually takes minutes but can take up to 48 hours. You can check it with
  `nslookup ironminegames.com` or <https://dnschecker.org>.
- Recommended: verify the domain under **GitHub → Settings (your account) → Pages → Verified domains**
  so no one else can claim it.
- Once the site is live, confirm that <https://ironminegames.com/app-ads.txt> loads.
  AdMob looks for it there.

GitHub's documentation on this: [Managing a custom domain for your GitHub Pages site](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site).
