# AI Wala Dollar — Website

Static website for **AI Wala Dollar** (Learn AI • Earn Smart • Grow Online).
Honest beginner guides to make money with AI tools. No fake promises, no guaranteed income.

- Facebook: https://www.facebook.com/61598185623233/
- Instagram: https://www.instagram.com/aiwaladollar/

## Files

```
index.html                  Home page
about.html                  About the brand
contact.html                Contact via Facebook / Instagram
privacy.html                Privacy policy
disclaimer.html             Earnings disclaimer
blog/5-free-ai-tools.html   Article: 5 Free AI Tools to Start Making Money Online
blog/ai-scam-warning.html   Article: If an AI App Promises $1,000 a Day, It Is Lying
style.css                   Shared styles (blue-teal / gold brand)
assets/logo.svg            Brand logo
sitemap.xml                 SEO sitemap
robots.txt                  Search engine rules
```

## Preview locally

From this folder:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000 in your browser.

## Deploy on GitHub Pages (free)

1. Create a GitHub account if you do not have one (the account owner must do this step).
2. Create a new **public** repository named exactly:
   - `leunaidus1993.github.io` — if your GitHub username is `aiwaladollar`, the site URL becomes `https://aiwaladollar.github.io/Leunaidus1993.github.io/`
   - Any other repo name also works, e.g. `ai-wala-dollar` → site URL `https://<username>.github.io/ai-wala-dollar/`
3. Upload **all files in this folder** to the repository root (keep the `blog/` and `assets/` folders as they are). You can drag-and-drop in the GitHub web UI: **Add file → Upload files**.
4. In the repository, go to **Settings → Pages**.
5. Under **Build and deployment**, set **Source: Deploy from a branch**, branch **`main`**, folder **`/ (root)`**, then **Save**.
6. Wait 1–2 minutes. GitHub shows your live URL at the top of Settings → Pages.

### Important: update the site URL

The SEO tags (canonical, Open Graph, `sitemap.xml`, `robots.txt`) currently use the placeholder
`https://aiwaladollar.github.io/Leunaidus1993.github.io/`. If your final GitHub Pages URL is different, find-and-replace
that address in all `.html` files, `sitemap.xml` and `robots.txt` with your real URL, then push again.

### After going live

- Add the website link to the Facebook Page bio and Instagram bio link.
- Submit `sitemap.xml` in Google Search Console (free) so articles get indexed faster.
- New article? Copy a file in `blog/`, edit the text and SEO tags, link it from `index.html`, and add it to `sitemap.xml`.
