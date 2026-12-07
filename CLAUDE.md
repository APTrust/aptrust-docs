# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

`aptrust-docs` is the scaffolding for the unified APTrust documentation site (https://docs.aptrust.org), built with MkDocs Material and the `mkdocs-monorepo-plugin`. **This repo does not contain most of the documentation content.** It combines five separately-maintained doc repos into one site at build time:

| Tab | Source repo | URL path | Nav defined in |
|---|---|---|---|
| User Guide | APTrust/userguide | `/user-guide/` | `repos/userguide/mkdocs.yml` |
| DART | APTrust/dart-docs | `/dart-docs/` | `repos/dart/mkdocs.yml` |
| Registry | APTrust/registry-docs | `/registry-docs/` | `repos/registry/mkdocs.yml` |
| Preservation Services | APTrust/preserv-docs | `/preservation-services-docs/` | `repos/preserv/mkdocs.yml` |
| TDR | APTrust/tdr-docs | `/tdr/` | `repos/tdr/mkdocs.yml` |

`docs/` in *this* repo only holds: the landing page (`index.md`), the API reference page (`api.md` + `member_api_v3.yml`), two bridge pages that link out to aptrust.org (`documentation.md`, `policies.md`), an accessibility page, and `stylesheets/extra.css`.

Sub-repos are cloned into `repos/` (not `docs/`) at build time so MkDocs's own file scanner doesn't pick up their markdown as a second, duplicate copy of the content. `repos/` is gitignored and never committed — it's created fresh by cloning in CI or manually for local builds. (Until 2026-10-12 the clones were tracked as gitlinks with no `.gitmodules`, which made every `git pull` inside one show up as `modified: repos/<name> (new commits)`; don't `git add -f` them back.)

Before editing content, check which repo actually owns it: nav sections that resolve via `!include ./repos/<name>/mkdocs.yml` live in that sub-repo, not here. Only `index.md`, `api.md`, `documentation.md`, `policies.md`, `accessibility.md`, and the theme/CSS overrides belong in this repo.

## Commands

```bash
# Python is managed with uv: `uv run --with-requirements` runs mkdocs from requirements.txt
# without a project venv (or: pip install -r requirements.txt, then plain `mkdocs ...`)

# Clone the sub-repos into repos/ (required before serve/build — repos/ is gitignored, not committed)
git clone --depth 1 https://github.com/APTrust/preserv-docs  repos/preserv
git clone --depth 1 https://github.com/APTrust/registry-docs  repos/registry
git clone --depth 1 https://github.com/APTrust/dart-docs      repos/dart
git clone --depth 1 https://github.com/APTrust/userguide      repos/userguide
git clone --depth 1 https://github.com/APTrust/tdr-docs       repos/tdr

uv run --no-project --with-requirements requirements.txt mkdocs serve   # http://127.0.0.1:8000 (.claude/launch.json uses :8123)
uv run --no-project --with-requirements requirements.txt mkdocs build   # write static site to ./site/
```

There is no lint/test suite. `mkdocs build` (without `--strict`) is the closest thing to a correctness check — it will still succeed with broken internal links, since `--strict` is intentionally disabled (see "Known constraints" below). Broken links are only reported at **INFO** level (`contains an absolute link`, `unrecognized relative link`), so grep the build log for those after touching links; a clean build has none for `preservation-services-docs/` or `registry-docs/` pages.

## Architecture

- **`mkdocs.yml`** is the root config: theme, plugins, and the `nav:` block that stitches the five sub-repos together via `!include ./repos/<name>/mkdocs.yml` entries. Adding/removing/reordering a top-level tab means editing this file.
- **`mkdocs-monorepo-plugin`** reads each sub-repo's own `mkdocs.yml` for its nav tree and `docs_dir`, then merges all of them into one site build.
- **`overrides/`** is the Material theme's `custom_dir`. It holds two kinds of thing. **`overrides/partials/`** are *forks* of specific mkdocs-material 9.6.7 templates — `nav.html`, `nav-item.html`, `toc.html` and `header.html` render the sidebar and header chrome as real headings and real buttons instead of Material's CSS-only `<label>` + checkbox pairs (plus the pre-existing `copyright.html` and `search.html`); see the **Accessibility** section below before editing any of them, and note that `requirements.txt` pins the theme version because of these forks. **`overrides/main.html`** extends `base.html` to inject Matomo analytics and the remaining WCAG 2.2 AA JS (focus trap for the mobile drawer, bridging the new buttons to the checkboxes that still hold their state, aria-current, external-link `target="_blank"` + "opens in new tab" treatment, swagger iframe titling, skip-link fallback). These exist because Material's stock templates have accessibility gaps — read the inline comments before changing header/nav/drawer behavior, they explain *why* each patch exists, not just what it does. The same file also carries two bug fixes that are not accessibility patches: the swagger iframe sizing/dark-mode fallback described under "Known constraints", and an inline `<style>` in `extrahead` that sizes Material's inline SVG icons. Those icons carry only a `viewBox`, so with no stylesheet applied the header logo renders ~1500px square in black — visible as a flash because `navigation.instant` swaps the stylesheet `<link>` elements on every navigation, and a cold or revalidating fetch leaves a gap with nothing applied. The rule is inline (no network dependency, and Material's head swap only touches `<link>`s) and wrapped in `:where()` so it has zero specificity and never overrides Material's own icon sizing.
- **`docs/stylesheets/extra.css`** adds search-result site-label badges and external-link indicators, plus the styling that supports the partial overrides: user-agent resets for the new `<button>`/`<h*>` nav elements, the breakpoint rules that show exactly one of each section heading/toggle pair, and a block of compatibility shims for Material rules that select on `[for=__drawer]`/`[for=__toc]` (see **Accessibility**). The badge selectors are keyed to each sub-repo's `site_name`-derived URL prefix — if a sub-repo's `site_name` changes, the matching `href*=` selector here must change too. It also carries the active-tab indicator — a white bar on `.md-tabs__item--active` — which exists because the tab-contrast fix forces every tab to `opacity: 1`, erasing Material's only active-tab cue (inactive tabs at 0.7); `overrides/main.html` mirrors it with `aria-current` on the active tab link. Below 76.25em, where the tab bar is hidden, the same information is a section label stacked under the site name in the header (`.aptrust-section`, rendered in `overrides/partials/header.html`); that header topic is *not* swapped by instant navigation, so `main.html` re-syncs its text from the active tab on every `document$` — don't drop that block as redundant with the template. It also carries the focus-ring colour token (see **Accessibility**) and two contrast blocks (WCAG 1.4.3 for code-block tokens, 1.4.11 for the collapsible admonition arrow); the arrow block is **split into `[data-md-color-scheme="default"]` and `[data-md-color-scheme="slate"]` halves and must stay split** — the two schemes need opposite adjustments and collapsing them to one value per type drops slate below 3:1. See the comment on that block for why it targets 4.5:1 rather than the 3:1 the criterion asks for.
- **API page**: `docs/api.md` embeds `docs/member_api_v3.yml` via `<swagger-ui src="member_api_v3.yml"/>` (the `mkdocs-swagger-ui-tag` plugin). The committed YAML copy is a fallback for offline `mkdocs serve`; in CI it's overwritten on every build by curling the live spec from `APTrust/registry` (master branch, `member_api_v3.yml` at repo root — note: the *registry* repo, not *registry-docs*). Don't hand-edit the committed spec at all: it won't persist to prod, and the nightly run (see the workflow bullet below) commits the upstream version back over it on `main`. `api.md` also sets `hide: toc` in its front matter: the whole reference lives inside the iframe, so the page generates no headings and Material's secondary sidebar would otherwise sit there as 266px of empty space. Hiding it hands that column to the iframe (757px → ~1032px) without touching `.md-grid`, so the header, tab bar, left nav and footer stay aligned with every other page.
- **`.github/workflows/build-and-deploy.yml`** builds and deploys to `gh-pages` via `peaceiris/actions-gh-pages` (force-orphan, custom domain `docs.aptrust.org`). It fires on: push to `main` in this repo, manual `workflow_dispatch`, `repository_dispatch` (`sub-repo-updated`) sent by each sub-repo's own `notify-parent-docs.yml` workflow when *its* main/master changes, and a nightly `schedule` at 07:00 UTC. That dispatch requires a fine-grained PAT (owned by the `aptdeploy` service account; Contents: Read and write on `APTrust/aptrust-docs`; 366-day expiry) stored as a secret in each sub-repo — but **the secret name differs per repo**: `DOCS_DISPATCH_TOKEN` in `userguide`, `registry-docs`, `preserv-docs` and `tdr-docs`, `DOCS_DISPATCH_PAT` in `dart-docs`. Read the sub-repo's own `notify-parent-docs.yml` before touching either; a rotation that updates only `DOCS_DISPATCH_TOKEN` strands dart-docs on the dead token, and that fails silently — the sub-repo's notify run goes red, but the nightly build below re-clones all five sub-repos anyway, so the content still ships within 24 hours and nobody reports an outage. The nightly schedule exists because the Member API spec lives in `APTrust/registry`, which sends no dispatch here — on `schedule` and `workflow_dispatch` only, Step 5 commits the curled spec back to `main` when it differs, so the offline fallback copy stays current and spec changes get a git history. The commit lives in this workflow rather than a standalone sync workflow because `GITHUB_TOKEN` pushes don't trigger workflow runs (which is also why it can't loop) — a separate workflow would need a PAT to make the site redeploy.

## Known constraints

- **Page `<meta name="description">` comes only from per-page front matter — there is deliberately no `site_description` fallback.** Material's `base.html` prefers `page.meta.description` and falls back to `config.site_description`; setting the latter would stamp one identical boilerplate line onto every page that lacks its own, which is worse for search than letting Google generate a per-page snippet from real content. Use `description: >-` (folded **with** the strip indicator) — a bare `>` leaves a trailing newline that is emitted verbatim inside the `content="…"` attribute. Two gotchas when checking whether the tag is present: that embedded newline breaks single-line regexes, and `/api/` is reserialized by `mkdocs-swagger-ui-tag`'s BeautifulSoup post-page hook, which alphabetizes attributes (`content=` before `name=`) and self-closes void tags — so `grep '<meta name="description"'` reports a false negative on that page even when the tag is there. All five pages this repo owns carry a description; most sub-repo pages do not, and that has to be fixed in those repos.
- **`--strict` is intentionally off** in the build workflow: `dart-docs`'s nav currently references pages that don't exist in the repo. Don't add `--strict` back without first reconciling that nav (see the comment in `build-and-deploy.yml` Step 8).
- **Internal links in sub-repo content must be relative `.md` links** (`workers/ingest/validator.md`, `../../components/redis.md#querying-redis`), never root-relative (`/workers/ingest/validator`) or bare directory paths (`security`, `testing/#…`). A root-relative link resolves against the site root once merged under `/<prefix>/` and 404s; a bare path resolves against the page's own directory URL. Both kinds were the source of the 404s in Google Search Console (fixed 2026-12 in `preserv-docs` and `registry-docs`, about 50 links). `.md` links work in both the merged site and each sub-repo's standalone build, and MkDocs reports them if they break. Pages owned by this repo can keep root-absolute URLs to other tabs (`/user-guide/…`), as `index.md` does, because this repo's pages are served from the site root.
- **Cloudflare Email Address Obfuscation is off for this hostname, via a Configuration Rule (2026-12-07).** Zone-wide it rewrites every `mailto:` link into `/cdn-cgi/l/email-protection#…` plus a decoding script. Every user agent tested got the rewrite, Googlebot included, and that URL 404s when fetched directly, so it showed up in Search Console as "Not found (404)" from every page with an email link (the landing page, `accessibility/`, several DART pages). The rule, in Cloudflare under Rules → Configuration Rules:
  - name `docs.aptrust.org – disable email obfuscation`, custom filter `(http.host eq "docs.aptrust.org")`, setting **Email Obfuscation: Off**, nothing else
  - verified: `curl -s -A 'Mozilla/5.0 (compatible; Googlebot/2.1; +http://www.google.com/bot.html)' https://docs.aptrust.org/ | grep -c email-protection` went from 1 to 0, and the plain `mailto:help@aptrust.org` links are served again. The scoping could not be checked from outside, because `aptrust.org`, `/contact/` and `www.aptrust.org` carry no `mailto:` links either way; it rests on the filter expression.

  Don't use the zone-wide Scrape Shield toggle instead, and don't re-enable obfuscation here. If `/cdn-cgi/l/email-protection` reappears in Search Console, check this rule first; nothing in this repo controls it.
- **The http→https redirect lives in Cloudflare, not in this repo — and GitHub's "Enforce HTTPS" can never be turned on here.** `gh api repos/APTrust/aptrust-docs/pages` reports `"https_enforced": false`, and `PUT`ting `https_enforced=true` fails with `The certificate does not exist yet` (404). The hostname is **proxied through Cloudflare** — `dig docs.aptrust.org` returns Cloudflare IPs (172.67.x / 104.21.x), TLS is terminated with a Google Trust Services cert for `CN=aptrust.org`, and the origin response still carries `x-github-request-id`. GitHub can't complete its own ACME challenge behind that proxy, so it will never provision the cert `https_enforced` requires; don't waste time retrying that API call. (The four sub-repos are *not* proxied and do have `https_enforced: true`, which is why they differ.) Until 2026-08-24 this meant `http://docs.aptrust.org/` served **200**, giving all ~169 pages a crawlable `http://` twin that canonicalised to the https URL. Resolved with a Cloudflare **Single Redirect** rule, scoped to this one hostname rather than the zone-wide *Always Use HTTPS* toggle, so the rest of the aptrust.org zone is untouched:
  - match (wildcard): `http://docs.aptrust.org/*` → target `https://docs.aptrust.org/${1}`, **301**, *Preserve query string* **on** (it defaults to off, which silently drops `?h=` search-highlight params)
  - verified: every path maps 1:1, one hop, `?h=` survives, https requests don't re-fire the rule, and `aptrust.org`/`www.aptrust.org` behave exactly as before

  If `http://docs.aptrust.org/` ever starts returning 200 again, look in the Cloudflare dashboard (Rules → Redirect Rules) — there is nothing in this repo that could cause or fix it.
- **URL prefixes** for each tab come from that sub-repo's `site_name` in its own `mkdocs.yml`, not from this repo's nav labels. The plugin slugifies a `site_name` that contains spaces (`Registry Docs` → `/registry-docs/`) but uses an already-URL-safe one verbatim, case included — which is why `tdr-docs` sets `site_name: tdr`, not `TDR`.
- **`mkdocs-monorepo-plugin` never runs a sub-repo's `plugins:` block** — it reads only `nav` and `docs_dir` out of each sub-repo's `mkdocs.yml`. `repos/userguide/mkdocs.yml` declares two `redirects` entries (`bagging/index.md` → `depositing/index.md`, `bagging/tools.md` → `depositing/tools.md`); those were silently dropped, so `/user-guide/bagging/` 404'd on the live site while `aptrust.github.io/userguide/bagging/` still forwarded traffic to it. They are re-declared in **this** repo's `mkdocs.yml`, rewritten against the *merged* tree — hence the `user-guide/` prefix on both sides of each mapping. `redirects` must stay **after** `monorepo` in the `plugins:` list: it resolves targets in `on_files` from `files.documentation_pages()` keyed by `src_path`, so the merge has to have happened first, and an unresolvable target is only a `Redirect target … does not exist!` warning, not a build failure. Any future sub-repo `plugins:` entry has the same problem and has to be lifted here the same way.
- **`redirect_maps` also carries 20 legacy-URL redirects (2026-12-07)** for the 25 URLs Google Search Console reported as "Not found (404)" (slash and no-slash forms share an entry). Root-level `/workers/…`, `/components/redis/` and `/testing/` → their `preservation-services-docs/` pages; `/workers/restoration/{bag,file,glacier}-restorer/` → anchors on the single restoration page; `/preservation-services-docs/workers/overview` → `overview/`; `/user-guide/api/` → `/user-guide/registry/rest_api/`. Those URLs were never real pages. Broken links generated them, and the links are now fixed at source (see "Internal links in sub-repo content" above), but Google keeps re-crawling URLs it has already seen, so without these the 404s would persist and "Validate fix" would fail. They are meta-refresh pages with a canonical tag, and they are not in the sitemap. Keep them; they cost nothing, and removing one brings its 404 back. To add more, take the URL list from Search Console (Pages → Not found (404) → Examples) and check each one with a redirect-following crawl of a local build.
- **`search.share` is deliberately off** (removed 2026-08-24). Material's template ships the share control as `<a href="javascript:void(0)" data-md-component="search-share" data-clipboard-text="">`, but `bundle.js` **swaps those two attributes at runtime**: the `href` becomes `<current page>/?q=` and `data-clipboard-text` becomes `javascript:void(0)`. That left one real, crawlable self-link on every one of the ~169 pages. Googlebot renders JS, followed it, and Search Console began filing the `?q` URLs under "Alternate page with proper canonical tag" — harmless in itself (the canonical was honoured) but scaling to the whole site. Removing the feature from `theme.features` empties the `{% if "search.share" in features %}` guard in `overrides/partials/search.html`, so the anchor never reaches the DOM. Don't re-enable it without a plan for that link. `search.highlight` is unaffected: its `?h=` URLs only exist on client-rendered search results, which a crawler never triggers.
- **`mkdocs-swagger-ui-tag` is incompatible with `navigation.instant`.** The plugin appends its control script to the end of `<body>`, outside `[data-md-component=container]` — the only region Material replaces and re-executes scripts in during instant navigation. Reaching `/api/` from any in-site link therefore left the Swagger iframe at its default ~150px height (looking like it failed to load) and stuck in light mode until a hard refresh. `overrides/main.html` now reproduces the plugin's four jobs from inside `document$` (iframe height callback, `__init_is_dark_mode`, scroll-position feed, palette observer), written so it stays harmless when the plugin's own copy also runs on full page loads. Don't "clean up" that block as duplicate of the plugin — it is the only copy that runs on an instant navigation.
- **`navigation.instant` causes a flash of unstyled content on every navigation, and removing it was considered and deferred (2026-08-14).** On each in-site navigation Material adds the incoming page's stylesheet `<link>` elements and removes the outgoing ones in the same tick; the new elements only apply once loaded, so if that needs the network there is a window with no CSS attached. Measured mid-swap on `mkdocs serve`: `document.styleSheets` 6 → 3, `.md-header` background `rgba(0,0,0,0)`, `.md-nav__list` `list-style: disc` — the nav renders as a plain bullet list. **This is far worse locally than in production**: `mkdocs serve` sends no `Cache-Control`, `ETag` or `Last-Modified` at all, so every navigation refetches all four stylesheets and flashes; GitHub Pages sends `max-age=14400` + ETag, and the identical probe on docs.aptrust.org showed no gap in either direction (styles never detached, zero CSS requests during the swap). Production only hits the window on a genuine first visit or after that 4-hour window expires. Mitigation shipped: the inline icon-sizing `<style>` in `overrides/main.html` (see the `overrides/` bullet above), which keeps the flash to unstyled text instead of a ~1500px black logo. Dropping `navigation.instant` would eliminate it everywhere and retire three workarounds that exist only because of it (the swagger iframe patch, the sidebar scrollbar fix in `extra.css`, the icon guard) — and it measured nearly free on this site: with a warm cache a full page load is 33–86 ms to `domInteractive` and fetches 0 bytes beyond ~16 KB of gzipped HTML (all 13 subresources cached), versus 31–188 ms for an instant swap. It was kept anyway; the real costs of removing it are losing sidebar scroll position across pages and re-running `bundle.js` plus a 626 KB `search_index.json` worker rebuild on every load, which matters on low-end devices. Revisit only if the flash becomes a complaint from actual readers, not from local authoring.
- **MkDocs 2.0 is coming and will break this stack.** It removes the plugin system entirely and switches config from YAML to TOML with no migration path — that breaks `mkdocs-material` (the theme), `mkdocs-monorepo-plugin` (how the five sub-repos are stitched together), and this repo's `mkdocs.yml`. No release date yet; MkDocs 1.x keeps working but won't get further updates, and `mkdocs-material>=9.7.5` already pins `mkdocs<2.0` to prevent an accidental break. The Material maintainer's answer is [Zensical](https://zensical.org), a new (not forked) static site generator aiming to be a drop-in replacement for MkDocs 1.x — plugin-ecosystem support, including monorepo-style multi-repo merging, is not yet complete. Don't touch `requirements.txt`/`mkdocs.yml`/CI over this pre-emptively; re-check Zensical's plugin compatibility (especially anything replacing `mkdocs-monorepo-plugin`) before planning a migration. Source: https://squidfunk.github.io/mkdocs-material/blog/2026/02/18/mkdocs-2.0/

## Accessibility

The site is audited externally (Ablr) against WCAG 2.2 AA. **Read this before
touching anything in `overrides/` or the sidebar.**

### The rule that keeps getting broken

**ARIA cannot repair the wrong element.** Material for MkDocs builds its header
and sidebar chrome out of CSS-only `<label>` + hidden-checkbox pairs. A `<label>`
maps to `generic`, and ARIA in HTML permits **no `role` and no `aria-label`** on
it. Two separate rounds of audit findings came from trying to patch those labels
with ARIA instead of rendering the right element:

- `role="heading"` on `label.md-nav__title` — invalid, so AT discarded it and the
  auditor re-reported "the visual headings still announce as clickable".
- `aria-label` on `label.md-header__button` — a *serious* axe
  `aria-prohibited-attr` violation on every page.

Both are fixed by template overrides that emit real `<h2>`–`<h6>` and real
`<button>` elements. The hidden checkbox stays as the state holder, so Material's
own `:checked ~ …` CSS is untouched; small handlers in `overrides/main.html`
bridge button to checkbox and keep `aria-expanded` truthful.

### Sidebar section headers are viewport-dependent — do not "simplify" this

Every one of Material's `.md-nav__item--section` rules is scoped to
`@media (min-width: 76.25em)`. So the same nav item is two different things:

| Width | What it is | What we render |
|---|---|---|
| ≥ 76.25em (desktop) | inert visual heading — the theme sets `pointer-events: none` and leaves `tabindex` empty **on purpose** | real `<h3>`/`<h4>` |
| < 76.25em (drawer) | genuine slide-in panel toggle, with a chevron | real `<button aria-expanded aria-controls>` |

`overrides/partials/nav-item.html` renders **both** and CSS shows exactly one
(`display: none` also removes the other from the accessibility tree, so AT never
meets one item with two roles). Rendering only the heading strands every child
page in the mobile drawer; rendering only the toggle reproduces the original
finding on desktop.

**Section headers must never be given a `tabindex`, a `role`, or an event
handler.** The regression that failed the re-audit was a JS sweep over
`label[for^="__nav_"]` that forced `tabindex="0"` onto them, creating
keyboard-focusable controls that were `pointer-events: none` and whose checkbox
did nothing — precisely "announces as Clickable, but doesn't redirect the user".

### The drawer is a stack of panels — only the top one may be interactive

This is the fix for Ablr's 1.4.10 (Reflow) finding, which was reported *twice* as
not fixed. Material's mobile drawer stacks absolutely-positioned panels, and at
the drawer breakpoint it moves the ones you cannot see with **a transform only**:

```css
.md-nav__toggle ~ .md-nav { display:flex; opacity:0; transform:translateX(100%) }
```

No `display:none`, no `visibility:hidden` — so every link in every collapsed
panel stays focusable and stays in the accessibility tree, one full drawer-width
off-canvas. (Above 76.25em Material uses `visibility:collapse` for the same
state, which is why this is a *mobile-only* defect, i.e. exactly the reflow
case.) An **open** panel is opaque and `z-index: 1`, so it also completely covers
its parent panel. Meanwhile `setTabindex(true)` in `overrides/main.html` strips
`tabindex="-1"` from every sidebar control when the drawer opens, so nothing else
holds them back either.

Measured on `/user-guide/` at 320px before the fix: **224 of 225 sidebar controls
were tabbable and only ~20 were on screen.** Tabbing off "Preservation Actions"
landed in its collapsed panel at `x=242`; the browser scrolled to reveal the
focused element and shoved the visible panel out of view — the auditor's "the
submenu items under the expanding menu items disappear". After the fix: **10.**

The "Drawer reflow" block in `docs/stylesheets/extra.css` fixes this with three
rules, all scoped to `max-width: 76.234375em`:

1. collapsed panel → `visibility: hidden`
2. a panel with an open direct child → its own title, Close button and list →
   `visibility: hidden`
3. the open panel → `visibility: visible`

`visibility` is the right property precisely because it is **the only one a
descendant can turn back on**, which is what lets rules 2 and 3 compose. Do not
substitute `display:none` — the panels would stop animating and rule 3 could not
undo rule 2.

Two consequences that must not be "cleaned up":

- **Every panel carries its own Close button** (`nav-item.html`, next to the back
  button). `nav.html`'s copy lives at the root of the stack, so on any page whose
  section panel is open — nearly every page — it is covered, and after rule 2 it
  is correctly out of the tab order too. Only the panel on screen has a visible
  Close, so AT still meets exactly one.
- **The focus trap must test `visibility`, not just `offsetParent`.**
  `offsetParent` is null only for `display:none`, `position:fixed` and detached
  nodes, so it does not notice these rules at all. That is what `focusables()` in
  `overrides/main.html` is for; without it the first/last calculation points at a
  hidden panel and Tab walks straight out of the drawer.

### Every drawer panel needs a heading — the panel header is two elements

Ablr's 1.3.1 "Visual heading text is not marked as heading" finding. Upstream
makes a panel's whole 5.6rem header one `<label for>`, and an earlier fix here
made it one `<button>` — either way the panel's visible title announced as a
control, not a heading. Combined with the reflow rules above (which hide every
covered panel), that left the open drawer exposing **no headings at all** on any
page inside a section: rotor navigation in the sidebar was simply dead.

`nav-item.html` and `toc.html` now split the header the same way `nav.html`
already splits the root drawer title:

| Part | Element | Why |
|---|---|---|
| back control | icon-only `<button class="md-nav__back-button">`, `aria-label="Back to <parent>"` | Material already draws the chevron as an absolutely-positioned 1.2rem icon inside the header's 3rem of top padding, so it was never on the same line as the title text — only wrapped in the same control. |
| panel title | real `<h2>`–`<h6>` | Same level the desktop section header for that item uses (`h{level+2}`, capped at h6), so the two can never disagree. |

`extra.css` gives the button an explicit 2.2rem (44px) box for WCAG 2.5.8 and
switches the chevron inside it to static flow so it centres there instead of
positioning against `.md-nav__title` — which lands it on exactly the pixels it
occupied before. **The drawer is visually identical**; only the semantics moved.

The heading must never end up inside the button again: `check.mjs` asserts both
that the open drawer exposes at least one heading (`drawer-without-heading`) and
that no exposed heading sits inside a control (`drawer-heading-inside-control`).

### Do not let `.md-sidebar__scrollwrap` stay scrollable in the drawer

This is the *mechanism* behind the reflow finding, and it is worth understanding
separately from the fix. The nested panels are absolutely positioned at
`translateX(100%)`, so the wrapper's `scrollWidth` is the width of every panel in
the tree — measured at 1210px for five levels. Material sets `overflow: hidden`
on it, which hides that overflow but leaves the box **scrollable**: anything that
reveals an element (focus, `scrollIntoView`, an anchor jump) drags the entire
drawer sideways. Setting `wrap.scrollLeft = 300` by hand moved the whole nav to
`x = -387`.

`extra.css` therefore sets `overflow: clip` on it at the drawer breakpoint — same
painting, no scroll container, so the browser cannot move it at all. It must be
the shorthand: per CSS Overflow 3, `clip` on one axis computes back to `hidden`
unless the other axis is also `clip`, so `overflow-x: clip` alone silently does
nothing (this was tried first and measured as a no-op). Vertical scrolling in the
drawer is done by `.md-nav--primary .md-nav__title ~ .md-nav__list`, which is
untouched; on desktop this wrapper is the sidebar's real scroll container, so the
rule is scoped to `max-width: 76.234375em`.

### The drawer focus trap has to handle focus that is already outside it

Ablr's 2.4.3 "Keyboard focus is not maintained in modal" finding, reported three
times. The trap wrapped correctly at both ends of the ring — that part was never
broken — but it only ever acted when `document.activeElement` was the first or
last stop. **Focus sitting outside the drawer entirely was not a case it had.**

That state is reachable, and by the most ordinary route there is: `activateTrap`
deliberately waits 280ms before moving focus into the drawer, so the CSS slide-in
can finish before VoiceOver's cursor lands (see the comment there). For that
280ms focus is still on the header hamburger the user just clicked — and Tab from
there walked straight on to the next header control. Measured before the fix, on
every page and at both drawer widths: one Tab immediately after opening landed on
the header's palette toggle.

Two additions close it:

- `trapHandler` now checks `sidebar.contains(document.activeElement)` first and,
  if focus is outside, pulls it to the first (or last, on Shift) stop.
- a `focusin` listener holds focus for everything that is not a Tab — a click on
  the page behind, a programmatic `focus()` from the theme's own keyboard
  shortcuts, a screen reader jumping by role.

**The `focusin` guard is armed inside the 280ms timeout, not in `activateTrap`,
and it is torn down before `deactivateTrap` restores focus to the hamburger.**
Both matter. Arming it early makes it fight the initial focus; removing it late
means closing the drawer immediately drags focus back into it. The timeout also
checks a `trapActive` flag, because a drawer opened and closed again inside those
280ms would otherwise arm a guard with nothing to guard — focus trapped for good,
with no drawer on screen.

`focusables()` also has to match everything focusable, not just `a` and `button`:
the scrollable `.md-nav__list` containers carry `tabindex="0"` (the Safari scroll
fix) and are genuine tab stops, so leaving them out miscounts both ends of the
ring.

Six teardown paths were verified with real key presses — Escape, Tab after close,
open-and-close inside the 280ms window, the in-drawer Close button, a backdrop
click, and resizing to desktop with the drawer open. `check.mjs` guards the first
three plus both ring directions; see `probeFocusTrap`.

### Overridden partials are forks — re-diff them on upgrade

`overrides/partials/{nav,nav-item,toc,header}.html` are copies of
mkdocs-material 9.6.7's templates with marked edits. `requirements.txt` pins
`mkdocs-material==9.6.7` **because of this**. Each file's header comment carries
the upstream md5; diff against the installed theme before bumping the pin.

`docs/stylesheets/extra.css` also carries a "Compatibility shims" block, and it
is load-bearing: several Material rules select on the literal attributes
`[for=__drawer]`, `[for=__search]` and `[for=__toc]`, which stopped matching once
those elements were no longer `<label>`s. Each shim reproduces one upstream rule
against the equivalent class or data attribute, at the same breakpoint. Missing
one is a *visual* regression that the automated check cannot see — the hamburger
reappearing on desktop, the drawer header losing its indigo background — so
always eyeball the header and sidebar at both widths after touching a partial,
and re-diff these shims when bumping the theme.

Two things are deliberately *not* converted: the **palette toggles** (their
`<input type="radio">` is only visually hidden, so it stays focusable, in the
accessibility tree, and already carries a valid `aria-label` — the `<label>` is
just the icon), and the **overlay backdrop** (decorative; Escape and the drawer's
Close button are the real exits).

### The focus ring is one token, split by scheme — keep it split

Ablr's final finding of the 2026-08 round. Every focus ring in `extra.css` is
`var(--aptrust-focus-ring)`, defined twice: `#A55E00` on `:root` (the light
scheme) and `#FFD600` under `[data-md-color-scheme="slate"]`.

It shipped as the yellow in **both** schemes, under a comment claiming "13:1 on
white". That number had been measured against black. `#FFD600` on white is
**1.41:1** — which is what the auditor's Colour Contrast Analyser reported, and
nowhere near the 3:1 that 1.4.11 and 2.4.11 want of a focus indicator. On the
slate surface the same yellow is ~11:1, so this was only ever a light-scheme
defect, and one value cannot fix it for both — the same constraint that keeps
the admonition-arrow block split.

Three rules about it:

- **One solid colour per scheme, never a two-tone ring.** A yellow band with a
  dark companion band passes on the numbers, but it hands an eyedropper a
  failing band to land on — exactly how the admonition-arrow fix got re-reported
  as unchanged. Every sampled pixel of this ring passes.
- **Sidebar rings keep their inset (`-2px`) offsets.**
  `.md-sidebar__scrollwrap` is `overflow: clip` at the drawer breakpoint, so an
  outward ring on a sidebar control would be clipped away.
- **Surfaces that are not the page or the header need their own rule.** Three
  exist: the header/tab bar keeps a white ring on indigo (6.86:1); the footer
  takes the yellow in both schemes because it is dark in both (amber would only
  reach 3.6:1 there); and the whole search UI takes the token, because focusing
  the field activates the search and the active form is the *page* surface —
  white in default, `#1e2129` in slate — where the header's white ring measured
  **1:1**. That one is not in the auditor's report; the probe below found it.
  Note the search form only fades to its final colour a few frames after focus,
  so anything measuring it has to let it settle first.

### Verifying — do both before telling the auditor to retest

**1. Automated.** `cd tools/a11y-check && npm run a11y` — 8 pages x 4 viewport
states, axe-core plus assertions read from Chrome's real accessibility tree and
two key-press-driven probes. See `tools/a11y-check/README.md`. Two evidence packs
to send the auditor: `report/*.ax.json` shows the role and name the screen reader
actually receives, and `report/*.focus.json` shows the focus ring's measured
colour, background and contrast ratio at every keyboard stop in both palettes.

The `mobile-320-drawer` state carries the reflow assertion: with the drawer open,
every tabbable sidebar control must be on screen *and* be the topmost element at
its own centre (`tabbable-offscreen-in-drawer` / `tabbable-covered-in-drawer`).
Strip the "Drawer reflow" block from `extra.css` and it reports hundreds of
failures — that is the check being non-vacuous, and worth re-confirming if you
ever rework those rules.

`focus-ring-low-contrast` guards the ring token the same way, in both palettes.
Point `--aptrust-focus-ring` back at `#FFD600` and it reproduces the auditor's
reading exactly (`#ffd600 ring on #ffffff = 1.41:1`) on every light-scheme page.
As shipped, the worst ratio anywhere on the site is 5:1.

**2. Manual, with VoiceOver.** Automated checks cannot confirm how a screen
reader speaks. At 1280px and at 375px:

- Rotor → Headings lists the sidebar section headers. Each announces
  **"heading level N"** — never "clickable".
- Tab through the sidebar on desktop: section headers are **skipped entirely**.
- In the mobile drawer: section items announce **"<name>, collapsed/expanded,
  button"**, and Enter/Space visibly slides the panel in.
- Open the drawer: focus lands on the first control of the panel that is on
  screen — **Close** at the root, the **back button** inside a section panel.
  Tab stays trapped inside, Escape closes and returns focus to the hamburger.
- Rotor → Headings **inside the open drawer** lists exactly one heading: the
  title of the panel on screen. Walking back with the ← button walks the heading
  back up too ("Preservation Actions" → "User Guide" → the site name).
- In the drawer at 320px, Tab all the way round: every stop must be on a control
  you can see, and the visible panel must never scroll itself out of view.
- Tab to the search field in both palettes and look at the ring on the white
  (or slate) search sheet — that surface is the one place the header's white
  ring used to disappear.
- The sidebar logo is silent (decorative); the header logo still announces as the
  home link.

### Gotcha when testing locally

`mkdocs serve` does **not** watch `overrides/`. Editing a template there will not
trigger a rebuild — touch a file under `docs/` or restart the server, or you will
spend a while debugging markup the browser never received.

## Keeping docs in sync

`README.md` and this file cover overlapping ground (repo structure, build steps, workflow triggers) for two different audiences — README for humans, this file for Claude. When a change touches either one (adding a sub-repo, changing the build/deploy workflow, adding a new page type), check whether the other needs the same update too.

## Adding things

- **New sub-repo tab**: add an `!include` entry to `nav:` in `mkdocs.yml`; add a matching `git clone` line to the workflow's Clone step; add `notify-parent-docs.yml` + `DOCS_DISPATCH_TOKEN` to the new sub-repo (that name, not dart-docs's `DOCS_DISPATCH_PAT`); add a badge selector to `docs/stylesheets/extra.css`.
- **New Swagger/API page**: copy the spec into `docs/` (avoids cross-origin fetch issues locally), reference it with `<swagger-ui src="../your-spec.yml"/>`, add it to `nav:`, and if the spec lives in another repo add a `curl` refresh step to the workflow like the existing Member API step.
- **New bridge page**: add a markdown file in `docs/` linking to the external content, then add it to `nav:`.
