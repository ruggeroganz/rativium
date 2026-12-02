# rativium

Temporary "coming soon" landing page for **www.rativium.com**, served with GitHub Pages.

## Files

- `index.html` — the landing page (self-contained: inline CSS, no external dependencies)
- `favicon.svg` — site icon
- `404.html` — redirects any unknown path to the home page
- `CNAME` — custom domain for GitHub Pages (`www.rativium.com`)
- `.nojekyll` — serve files as-is, without Jekyll processing

## Publishing

1. Repository **Settings → Pages → Build and deployment**: Source = *Deploy from a branch*, Branch = `main` / `(root)`.
2. Custom domain: `www.rativium.com` (already set by the `CNAME` file).
3. DNS at the domain registrar:

   | Type  | Host  | Value |
   |-------|-------|-------|
   | CNAME | `www` | `ruggeroganz.github.io` |
   | A     | `@`   | `185.199.108.153` |
   | A     | `@`   | `185.199.109.153` |
   | A     | `@`   | `185.199.110.153` |
   | A     | `@`   | `185.199.111.153` |

   With the apex records in place, GitHub redirects `rativium.com` to `www.rativium.com`.
4. Once the certificate is issued, tick **Enforce HTTPS** in Settings → Pages.
