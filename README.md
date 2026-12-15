# DeepStack Digital

The official website for DeepStack Digital. It also hosts the app's Privacy Policy and Support pages for the app stores.

Live: https://deep-stack-digi.github.io/deepstackdigital.github.io/

## Local preview

```bash
python3 -m http.server 8000
```

Open http://localhost:8000/. `404.html` uses live URLs, so it only looks right once deployed.

## Files

```
index.html               Home
privacy/index.html       Privacy Policy
support/index.html       Support
404.html                 Not-found page
assets/css/styles.css    All styles; design tokens are at the top
assets/img/              Logo, favicon, touch icon, social (OG) image
.nojekyll                Serve the files as they are
```

There is no build step. The header and footer are repeated in all four pages, so edit them in each one.

## Deploy

Push to `main`. GitHub Pages is already on, serving from the root of `main`.

```bash
git push origin main
```

## Custom domain (optional)

1. Add a `CNAME` file in the root containing only the domain, such as `example.com`.
2. At your DNS provider, add apex **A** records: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`.
3. Add apex **AAAA** records: `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153`.
4. Add a **CNAME** record for `www` pointing to `deep-stack-digi.github.io`.
5. In the repo's Settings → Pages, set the domain and turn on **Enforce HTTPS**.
6. Replace `https://deep-stack-digi.github.io/deepstackdigital.github.io/` with the new base URL in the canonical, `og:url` and `og:image` tags of every page, in all of `404.html`'s links, and in this README.

## Before launch

Replace every bracketed placeholder. To list what is left:

```bash
grep -o '\[[^]]*\]' index.html privacy/index.html support/index.html 404.html | sort -u
```

### All pages (header and footer)

- [ ] `[hello@yourdomain.com]` (also in `mailto:` links)
- [ ] `[terms-link]`: add a Terms of Use page or URL, or remove the footer link
- [ ] `[Year]`
- [ ] `[LLC]`
- [ ] `[City, State]`

### Home (`index.html`)

- [ ] `[App name]`
- [ ] `[Category]`
- [ ] `[Android / iOS]`
- [ ] `[One or two sentences on what the app does and who it's for.]`
- [ ] `[google-play-link]`
- [ ] `[app-store-link]`

### Privacy Policy (`privacy/index.html`)

- [ ] `[App name]`
- [ ] `[Android / iOS]`
- [ ] `[Month DD, YYYY]` (effective date)
- [ ] `[In one or two sentences, say what the app does and whether it collects any personal data.]`
- [ ] `[Information you give us, for example an email address when you create an account.]`
- [ ] `[Information collected automatically, for example crash reports, device model and OS version.]`
- [ ] `[Data that stays only on your device and is never sent to us.]`
- [ ] `[To provide and maintain the app.]`
- [ ] `[To fix bugs and improve performance.]`
- [ ] `[To reply when you contact support.]`
- [ ] `[List each SDK or service the app uses, such as analytics, crash reporting or payments, with a link to that provider's privacy policy.]`
- [ ] `[How long each kind of data is kept, and how a user can ask for their account and data to be deleted.]`
- [ ] `[Say whether the app is directed at children under 13 and, if so, how you meet the rules that apply.]`
- [ ] `[The rights your users have in the regions you serve, such as access, correction and deletion, and how to use them.]`
- [ ] `[and let users know in the app]`
- [ ] `[privacy@yourdomain.com]`
- [ ] `[mailing address]`

### Support (`support/index.html`)

- [ ] `[App name]`
- [ ] `[support@yourdomain.com]` (also in the `mailto:` link)
- [ ] `[X]` (reply time in business days, and deletion time in days)
- [ ] `[Settings → About]`
- [ ] `[Explain the steps in the app, or say to email us from the address on the account and we will delete it within [X] days.]`
- [ ] `[Android X and later / iOS X and later]`
- [ ] `[x.y.z]`
- [ ] `[Android X+ / iOS X+]`
- [ ] `[Month DD, YYYY]` (last updated)

### Also

- [ ] Replace the text store buttons with the official Google Play and App Store badges
- [ ] Add the app icon and screenshot (swap each `.placeholder` box for an `<img>` with `alt` text)
- [ ] Write the real privacy policy and have it reviewed
- [ ] Terms of Use: link it or remove it
- [ ] Add `CNAME` if using a custom domain
- [ ] Review `assets/img/og-image.png`
