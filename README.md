# SECURITY FLOWS — static website archive

A self-contained, static copy of **www.securityflows.org**, captured from the Wix site on 3 December 2026. It has no dependency on Wix: plain HTML, one CSS file, images and PDFs. It can be hosted anywhere and opened locally.

## What's in it

| Folder / file | Contents |
|---|---|
| `index.html`, `introduction/`, `people/`, `publications/`, `contact/`, `privacy-policy/` | Main pages |
| `workshop-digital-methods/`, `about-6/`, `digital-methods-workshop/`, `how-to-un-do-borders-with-data/`, `connecting-interventions/` | Workshop pages (same URLs as on Wix) |
| `activity/`, `news/`, `activity/categories/…` | News listings (all posts, Activity, Blog) |
| `post/<slug>/` | All 64 news/blog posts |
| `images/` | 100 images (web-optimised, max 1600 px) |
| `files/` | 5 PDFs that were hosted on Wix and linked from the site |
| `CNAME`, `.nojekyll`, `404.html`, `sitemap.xml`, `robots.txt` | Hosting files (GitHub Pages ready) |

Every page keeps its original Wix address (e.g. `/people`, `/post/mess-and-data-borders`), so existing links and citations to the site will keep working once the domain points here.

**To preview locally:** open a terminal in this folder and run `python3 -m http.server`, then visit http://localhost:8000. (Double-clicking `index.html` also works for most pages.)

## Differences from the Wix site

- The **contact form** is gone (a static site can't receive form submissions); the contact page now only gives securityflows@kcl.ac.uk.
- **Email links on the People page** now go to the address they display. On Wix, most of them actually opened an email to alvina.hoffmann@kcl.ac.uk.
- Wix extras (search, share buttons, likes/view counts, the Wix cookie banner) are not included.
- Images are web-quality copies; the full-resolution originals are not included.
- The privacy policy was updated (December 2026) to describe hosting on GitHub Pages: no contact form, no cookies, GitHub logs visitor IP addresses for security.

## Hosting on GitHub Pages and keeping www.securityflows.org

1. Create a new **public** repository on GitHub (e.g. `securityflows-website`) and upload the *contents* of this folder (so `index.html` sits at the top level). Make sure the `CNAME` and `.nojekyll` files are included.
2. In the repository go to **Settings → Pages**, set *Source* to "Deploy from a branch", branch `main`, folder `/ (root)`. Save.
3. Under **Custom domain**, it should already show `www.securityflows.org` (from the `CNAME` file).
4. Only *after* steps 2–3 (GitHub warns that pointing DNS at Pages before adding the domain in the repository lets someone else claim it), go to your domain's DNS provider (Wix → Settings → Domains → Manage DNS records, if the domain is registered through Wix), and set:
   - `CNAME` record: host `www` → `<your-github-username>.github.io`
   - `A` records for the bare domain `securityflows.org` (host `@`):
     `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - Remove the old Wix `A`/`CNAME` records for `@` and `www`.
5. Wait for DNS to update (minutes to a few hours), then tick **Enforce HTTPS** in Settings → Pages.
6. Once the new site is confirmed live at www.securityflows.org, you can cancel the Wix Premium plan. **Keep the domain registration itself renewing.** If it was bought through Wix, consider transferring it to a registrar such as Cloudflare, Namecheap or Gandi so it doesn't depend on a Wix account.

(GitHub's current DNS values are documented at https://docs.github.com/pages/configuring-a-custom-domain-for-your-github-pages-site. Check there in case they have changed.)

Netlify, Cloudflare Pages or a university web server work just as well: upload the folder and point the domain at them following their instructions.

## Rebuilding

The archive was generated from extracted content by `build.py` (kept in the `_source/` folder next to this archive, if present). You normally won't need it: to change text, edit the relevant `index.html` directly.
