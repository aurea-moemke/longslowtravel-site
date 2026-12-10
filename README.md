# Long Slow Travel site

The static GitHub Pages site for publisher and product-family brand
**Long Slow Travel** and its first app, **LST Camino Planner**. The installed
iOS home-screen name is **LST Camino**.

AI-assisted work must begin with the canonical cross-repository
[README-AI.md](https://github.com/aurea-moemke/longslowtravel-backend/blob/main/README-AI.md)
in the backend repository.

## Production-readiness review (updated 16 November 2026)

See [the release review and remaining legal gates](docs/production-readiness-review.md).
Current follow-up branch: `fix/mapbox-privacy-disclosures`. The public privacy
policy now reflects the privacy report generated from the archived iOS build 42,
including Mapbox's declared unlinked location, SDK identifier, usage, performance,
and diagnostic data for app functionality and analytics. Privacy also explains day
journals and deletion behavior; Imprint includes the owner's public phone. A German
privacy review draft is in `docs/privacy-de-review-draft.md`, not on the public
policy page. Operator/provider/retention and SDK consent facts still need resolution.
Paid professional review is recommended, not a mandatory certificate; deferring it
does not defer compliance until revenue. No legal clearance is claimed. Live URLs
and device/browser behavior still need verification.

Keep route content and basemap downloads distinct in all future wording.
Trail Mode is foreground-only. Preserve the planning-aid safety warning.
Use `LST Camino` for iPhone Settings, not the longer App Store name.

## Pages

- `/` — branded LST Camino Planner landing page
- `/sarria-to-santiago/` — five-day Classic and nine-day Gentle walking guide
- `/support/` — public support, troubleshooting, and account-deletion guidance
- `/privacy/` — privacy policy aligned with the archived build 42 privacy report,
  current privacy manifests, and production behavior
- `/imprint/` — German provider identification for the independent operator

The site is plain HTML, CSS, and JavaScript. It has no build step, external font
request, analytics script, or cookie dependency.

The landing-page hero and final call to action link directly to the live App
Store listing at `https://apps.apple.com/app/id6804628214`. Every public page
also carries Apple's Smart App Banner metadata for app ID `6804628214`. Keep
both identifiers covered by the regression suite if the listing ever changes.

The landing page uses seven current, real iOS screenshots for Journeys, the
available Routes list, template creation, the full itinerary map, itinerary
days, the elevation profile, and a created personal schedule. Together they
show the actual route-selection and template-to-schedule flow. Keep those
checked-in assets synchronized with the public app UI when screenshots are
refreshed.
The screenshot frames crop the simulator's outer black edge without modifying
the source PNG files and keep every screenshot level rather than tilted. The
feature cards intentionally use brand color, type, and abstract decoration
instead of hand-built app-screen illustrations.

The route library follows the purchase model: Camino Francés, Camino
Finisterre, and Camino Português are the three paid route packs. The single
Português card explains its included Central and Coastal walking routes rather
than presenting them as separate purchases.

The developer-history card uses the original Camino Pilgrim app icon supplied
by its developer rather than a generated monogram.

The landing, Sarria guide and support pages are available in English, German, Spanish,
French, Italian, and Portuguese. The visitor can choose a language in the site
navigation; otherwise the site follows the saved choice or browser preference.
English is the fallback. The privacy policy remains authoritative in English,
and the provider imprint remains authoritative in German; the site makes that
clear when another interface language is active.

## Preview locally

From the repository root:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000/`.

## Tests

Run the public-identity regression checks from the repository root:

```bash
python3 -m unittest discover -s tests -v
```

## Publish with GitHub Pages

After merging to `main`, open the repository's **Settings → Pages** and choose:

- **Source:** Deploy from a branch
- **Branch:** `main`
- **Folder:** `/ (root)`

The production URLs are:

- Landing: `https://longslowtravel.com/`
- Support: `https://longslowtravel.com/support/`
- Privacy: `https://longslowtravel.com/privacy/`
- Imprint: `https://longslowtravel.com/imprint/`

Use these Support and Privacy URLs in App Store Connect.

## Custom domain

The root-level `CNAME` file declares `longslowtravel.com` as the GitHub Pages
domain. In **Settings → Pages**, set **Custom domain** to
`longslowtravel.com`. At the DNS provider, use these website records:

| Type | Host | Value |
| --- | --- | --- |
| A | `@` | `185.199.108.153` |
| A | `@` | `185.199.109.153` |
| A | `@` | `185.199.110.153` |
| A | `@` | `185.199.111.153` |
| CNAME | `www` | `aurea-moemke.github.io` |

Do not add the repository name to the `www` CNAME target. After GitHub finishes
issuing the certificate, enable **Enforce HTTPS** in the Pages settings.

These website records can coexist with the `api` CNAME, Proton MX records, and
Proton/Brevo verification or authentication TXT/CNAME records. Do not replace
those email or API records during the website cutover.

## Before public release

- Have the privacy policy reviewed for the operator's applicable legal and
  infrastructure requirements.
- Re-audit the policy and App Store privacy answers when analytics, crash
  reporting, advertising, uploads, new SDKs, or server-side location features
  are added.
- Update route availability or App Store calls to action only after those
  products are publicly available.
