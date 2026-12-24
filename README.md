# Oakland Labs Website

Static marketing + compliance website for **Oakland Labs LLC** and its apps — **Provenant**
(a collection-management app for sports memorabilia and autographs), **Timepiece Tracker**
(a watch-collection tracker), **Housepour** (a home bar tracker), and **Binderly - Card
Collection** (a multi-game trading card collection tracker, coming soon). Hosted on **GitHub Pages** at the custom domain
**[oaklandlabs.app](https://oaklandlabs.app)**.

Each app owns a directory (`provenant/`, `timepiece/`, `binderly/`, `housepour/`) holding its own landing page, legal pages,
and deep-link/email landing pages. **Is This Common Knowledge?** is a web product on its own domain
([isthiscommonknowledge.com](https://isthiscommonknowledge.com/)), so it has no directory here, only a homepage card and footer link. The root-level `privacy.html` / `terms.html` /
`delete-account.html` predate that split and cover Provenant; the app-scoped copies under
`timepiece/` are the ones the Timepiece Tracker app links to.

## Search & AI discoverability

- `robots.txt` allows everything except the email-unsubscribe pages, and explicitly welcomes
  AI search/assistant crawlers (GPTBot, ClaudeBot, PerplexityBot, Google-Extended, …).
- `llms.txt` is a plain-Markdown summary of the company and every app for LLMs. **Update it
  whenever an app launches, changes platforms, or gets a new page.**
- `sitemap.xml` lists every indexable page (canonical trailing-slash URLs) with `lastmod`.
- Every indexable page carries a `<link rel="canonical">`, Open Graph + Twitter tags, and a
  JSON-LD block (`Organization` / `WebSite` / `ItemList` on the homepage, `MobileApplication`
  on each app landing page, `WebPage` on legal/support pages). Keep App Store links and
  availability in the JSON-LD in sync with the visible copy. Deep-link and unsubscribe pages
  stay `noindex`.
- Each app with a screenshot gallery uses one set of WebP images in `assets/screenshots/`: the iPhone 6.9" App Store
  screenshots from the app's repo, resized to 720 px wide (`cwebp -q 82 -resize 720 0`). When updating a set, update the
  gallery captions (each plate's headline and subhead), alt text, and `screenshot` URLs in its app page together.
- Each released app page has an **App info** panel and a **changelog** (`#changelog`, one `<details>` per version, newest
  open). Entries are the release notes as shipped on the App Store, dated by App Store release. When a version ships, add
  its entry, move the *Latest* tag, and update the hero's version link, the App info panel, and the JSON-LD
  `softwareVersion` / `dateModified` together.

There is **no build step** — the site is hand-authored HTML/CSS.

## Styling

All pages share one stylesheet, `assets/site.css`: design tokens (colors, fonts) with automatic
dark mode, the sticky header, the footer, buttons, and per-page-type components. Each page sets
a class on `<body>` that selects its layout:

| Body class  | Pages                                                         |
|-------------|---------------------------------------------------------------|
| `page-home` | `index.html` (its own layout rules are inline in that file)   |
| `page-app`  | App landing pages: `provenant/about/`, `timepiece/`, `housepour/`, `binderly/` |
| `page-doc`  | Privacy, terms, support, and delete-account pages             |
| `page-card` | Deep-link, unsubscribe, store-redirect, and 404 pages         |

Every page has the same header and footer markup; the footer's last column links to the legal
pages of the app the page belongs to. When adding a page, copy the header/footer from a sibling
page of the same type. The palette comes from the Oakland Labs logo: ballpark cream, stadium
green, and brass, with a green-black dark mode. Fonts are Inter (text) and Instrument Serif
(headings); the homepage and 404 also load Anton for condensed capitals that echo the wordmark
(`--caps`). The homepage borrows lightly from a ballpark program: "The Lineup" of app cards, each
in its app's own colors with the app's logo as its main image, and "house rules". Store links
use Apple's and Google's official badges in `assets/badges/`. Keep new copy plain and
specific, and keep every claim true to the apps' privacy policies.

Released app landing pages also carry an app theme class next to `page-app`: `app-housepour`,
`app-provenant`, or `app-timepiece`. It swaps in that app's palette (accent, section labels, a hero
tint, store buttons) and display face (Fraunces, Oswald, Marcellus) for the hero and section
titles, with a dark variant for each. Values come from each app's theme tokens; keep them in sync
when an app's brand changes. The page loads its display face in its own Google Fonts link. The
header, footer, legal, and support pages stay in the neutral Oakland Labs style.
Edit the files, push to `main`, and GitHub Pages redeploys automatically.

## Architecture

```
                              ┌─────────────────────────────┐
                              │   Visitor's browser / app   │
                              └──────────────┬──────────────┘
                                             │  https://oaklandlabs.app
                                             ▼
                       ┌───────────────────────────────────────────┐
                       │              GitHub Pages                  │
                       │   (repo: Oaklandlabs.github.io, branch     │
                       │    main; CNAME → oaklandlabs.app;          │
                       │    .nojekyll = serve files as-is)          │
                       └──────────────────────┬────────────────────┘
                                              │
      ┌──────────────────┬────────────────────┼───────────────────┬─────────────────────┐
      ▼                  ▼                     ▼                   ▼                     ▼
┌───────────┐   ┌─────────────────┐   ┌────────────────┐  ┌──────────────────┐  ┌──────────────┐
│ Marketing │   │ Legal /         │   │ App-store      │  │ Deep-link        │  │ Site config  │
│           │   │ compliance      │   │ redirect       │  │ landing pages    │  │ & crawl      │
│ index.html│   │ privacy.html    │   │ provenant/     │  │ provenant/join   │  │ robots.txt   │
│ 404.html  │   │ terms.html      │   │  index.html    │  │ provenant/profile│  │ sitemap.xml  │
│           │   │ delete-account  │   │ (UA-sniffs →   │  │ provenant/       │  │ app-ads.txt  │
│           │   │  .html          │   │  store)        │  │  unsubscribe     │  │ .well-known/ │
└───────────┘   └─────────────────┘   └───────┬────────┘  └────────┬─────────┘  └──────┬───────┘
                                              │                    │                   │
                                              ▼                    ▼                   ▼
                                     ┌─────────────────┐  ┌──────────────────┐ ┌─────────────────┐
                                     │ App Store /     │  │ provenant://     │ │ Universal Links │
                                     │ Google Play     │  │ deep links into  │ │ (iOS) + App     │
                                     │                 │  │ the mobile app   │ │ Links (Android) │
                                     └─────────────────┘  └──────────────────┘ └─────────────────┘
                                                                   │
                       unsubscribe page ─────────────────────────►│
                       POSTs to Supabase edge function            ▼
                       (project ref xbwdrotfwiojupjphjzt)  ┌──────────────────┐
                                                           │ Supabase backend │
                                                           │ (email alerts)   │
                                                           └──────────────────┘

  Cookieless web analytics (Cloudflare Web Analytics) beacon is loaded on every top-level page.

  The timepiece/ directory mirrors this shape for the second app: timepiece/index.html
  (landing), timepiece/{privacy,terms,delete-account}/ (legal), and timepiece/unsubscribe/
  (POSTs to the *Timepiece* Supabase project, ref zdcbwdyxlfgmfdowjamf).
```

## Pages

| Path | Purpose |
|------|---------|
| `index.html` | Marketing homepage — hero, Provenant overview (available now), Timepiece Tracker (available now on iOS and Android), feature grid, about + contact. |
| `privacy.html` | Privacy Policy (CCPA/GDPR). Required by App Store & Play. |
| `terms.html` | Terms of Service. |
| `delete-account.html` | Account/data deletion instructions — **required for Google Play** compliance. |
| `404.html` | Branded not-found page. GitHub Pages auto-serves it on unknown paths. |
| `provenant/index.html` | "Get Provenant" — sniffs the user agent and redirects to the App Store (iOS) or Google Play (Android); shows both buttons on desktop. |
| `provenant/about/index.html` | Provenant marketing landing page — available-now badge, feature grid, links to its legal pages. |
| `provenant/join/index.html` | Group-invite landing. Reads a 6-char `?code=`, opens `provenant://groups/join?code=…`, falls back to download. |
| `provenant/profile/index.html` | Public-profile landing. Reads `?u=<username>`, opens `provenant://profile/<username>`, falls back to download. |
| `provenant/unsubscribe/index.html` | One-click email unsubscribe. POSTs the signed `?token=` to a Supabase edge function; supports re-subscribe. |
| `timepiece/index.html` | Timepiece Tracker landing page — App Store and Google Play links, feature grid, links to its legal pages. |
| `timepiece/privacy/index.html` | Privacy Policy for Timepiece Tracker. Linked from in-app Settings and the paywall (`src/config/links.ts` → `PRIVACY_URL`). |
| `timepiece/terms/index.html` | Terms of Service for Timepiece Tracker (`TERMS_URL`). |
| `timepiece/delete-account/index.html` | Account/data deletion instructions for Timepiece Tracker — required for Google Play. |
| `timepiece/unsubscribe/index.html` | One-click unsubscribe for the Timepiece wishlist digest. Same flow as Provenant's, pointed at the Timepiece Supabase project. |
| `housepour/index.html` | Housepour landing page — App Store and Google Play links, feature grid, links to its support and legal pages. |
| `housepour/privacy/index.html` | Privacy Policy for Housepour. Linked from the app's Settings → About and the paywall (`src/config/links.ts` → `LINKS.privacy`). Housepour has no account or backend; the policy covers on-device data, RevenueCat and ML Kit. |
| `housepour/terms/index.html` | Terms of Use for Housepour (`LINKS.terms`): the one-time Pro license, legal drinking age and responsible drinking. |
| `housepour/support/index.html` | Support page and FAQ for Housepour (`LINKS.support`): restoring Pro, backups, moving to a new phone. |

> Paths under `timepiece/` are directories with an `index.html`, so they resolve extensionless
> (`/timepiece/privacy`) — that's the exact form the app and edge functions link to.

## Integrations & configuration

| File / item | Role |
|-------------|------|
| `CNAME` | Maps GitHub Pages to `oaklandlabs.app`. |
| `.nojekyll` | Disables Jekyll processing so files are served exactly as committed. |
| `.well-known/apple-app-site-association` | iOS Universal Links — associates `/provenant/join` and `/provenant/profile` paths with the app (`3MV66VKC53.com.provenant.app`). |
| `.well-known/assetlinks.json` | Android App Links — verifies `com.provenant.app` via signing-key fingerprints. |
| `app-ads.txt` | Authorizes the AdMob publisher account for in-app ads. |
| `provenant://` | Custom deep-link scheme used by the join/profile landing pages. |
| Supabase (`xbwdrotfwiojupjphjzt`) | **Provenant** backend — powers `/provenant/unsubscribe`. |
| Supabase (`zdcbwdyxlfgmfdowjamf`) | **Timepiece Tracker** backend (separate project) — powers `/timepiece/unsubscribe`. |
| Cloudflare Web Analytics | Cookieless, privacy-first traffic analytics. Snippet is staged (commented out) on every top-level page — paste your Site Token and uncomment to activate. |

## How sign-ups work

There is **no waitlist / email-capture form** on the site. An earlier version had one, but it
posted to an unconfigured placeholder endpoint (`formspree.io/f/YOUR_FORM_ID`), so no submissions
were ever captured or viewable — it has been removed.

If you want to collect launch sign-ups later, wire a form to one of:

- **Supabase** (recommended for consistency) — the same backend already powering the unsubscribe
  flow. Add a table + a small edge function; submissions are then viewable in the Supabase
  dashboard / queryable via SQL.
- **Formspree** or similar — quickest path; create a form, drop in the real form ID, and
  submissions arrive by email and in the Formspree dashboard.

Whichever you choose, replace the placeholder before shipping so sign-ups actually land somewhere.

## Local development & deploy

```bash
# Serve locally from the repo root
python3 -m http.server 8000
# → open http://localhost:8000
```

Deploy by pushing to `main`; GitHub Pages rebuilds and serves within a minute. No compilation,
bundler, or dependencies.
