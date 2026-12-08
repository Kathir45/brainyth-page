# Brainyth 2.0 — standalone website

Preserves the original navy / indigo / mint design, CSS 3D devices, animations, portfolio, planner and consultation dialog. Adds industry solutions, development standards, four crawlable service pages and advanced SEO generation. No Lovable, dependencies or local lead database.

## Preview and Formspree

Node.js 18+ recommended. Run `npm start`, visit http://127.0.0.1:3000. Or open `index.html` for a design preview; use HTTP(S) for submission. All inquiry CTAs route to the existing consultation form (service pages preselect the service). The form sends name, business, email, phone, service, budget, timeline, project details and consent directly to `https://formspree.io/f/xeakolrq` via POST with `Accept: application/json`. It disables duplicate clicks while pending, validates required fields, uses `_gotcha`, displays confirmed success only after a successful Formspree JSON response and preserves fields/downloadable drafts on failure. No automatic retries. Your Formspree dashboard controls email notifications, spam filtering, submission limits and domain restrictions. Verify your recipient email and make one real test submission after hosting. The implementation passed simulated Formspree success and HTTP 429 error tests in Chromium (inline page rendering), including data retention and desktop/mobile overflow checks. Direct browser navigation was restricted; no real lead or email delivery was tested. The SEO build passed five-page metadata, internal-link, JSON-LD and sitemap checks.

## Production SEO and deployment

Your official domain was not supplied. Do not deploy preview output as a final SEO build. Once you know the domain, run (replace the example domain with yours):

```
npm run build -- https://your-domain.com
```

Alternatively set `SITE_URL` to the final HTTPS origin and run `npm run build`. Upload **only `dist/` contents** to the web root of your static host. It contains all five pages, CSS, JavaScript, logo, branded 1200x630 social card, robots.txt and sitemap.xml. The build inserts unique canonical URLs, Open Graph URLs/images, Twitter cards and Organization/WebSite/Service/BreadcrumbList JSON-LD. No false ratings, fake local business addresses or keyword stuffing. Sitemap is not generated without the real domain; a preview build deliberately omits absolute metadata. No analytics scripts by default.

Configure HTTPS and redirect HTTP, nonpreferred www/non-www and `/index.html` to your canonical origin/root in your host's settings. Ensure the host serves service pages directly (no SPA fallback) and returns HTTP 404 for missing pages. If adding CSP, allow `connect-src https://formspree.io` and `form-action https://formspree.io`. Consider long cache lifetime for versioned assets, compression, and real-world Lighthouse/PageSpeed testing after hosting. Keep content unique and update sitemap generation when adding pages.

After publishing: verify your domain in Google Search Console, submit `/sitemap.xml`, inspect homepage and service URLs, run Rich Results Test and Schema Markup Validator, and monitor indexing, search queries and Core Web Vitals. Service schema is semantic markup, not a guarantee of rich results. Search ranking is not guaranteed. Add genuine approved case studies, official contact information and finalize the privacy notice (retention, rights, contact and Formspree handling) before launch. No invented business contact details or client outcomes.

## Source

- `index.html`: homepage and consultation form
- `website-development.html`, `android-app-development.html`, `ecommerce-development.html`, `web-application-development.html`: dedicated service pages
- `styles.css`, `app.js`: theme, motion and interactions
- `seo-build.js`: domain-specific static output
- `server.js`: optional dependency-free preview server; no lead storage
- `assets/`: logo and social sharing image
