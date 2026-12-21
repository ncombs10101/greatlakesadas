# Great Lakes ADAS website

Static site for greatlakesadas.com, hosted on GitHub Pages.

- `index.html` — home page (services, coverage, revenue simulator, pricing, invoice payment, requests)
- `privacy/`, `terms/`, `sms-terms/` — legal pages
- `assets/` — styles, logo and images

Requests, quotes, invoice lookup and the portal button come from adasOne Website Connect (`https://app.adasone.io/w.js`, Great Lakes site key in `index.html`). If that script cannot load, the forms fall back to a pre-filled email to info@greatlakesadas.com.
