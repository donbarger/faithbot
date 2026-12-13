# Changelog

Notable changes to faithbot.tools. Newest first.

Format follows [Keep a Changelog](https://keepachangelog.com/). Dates are the
day the change went live — pushing to `main` publishes immediately.

---

## 2026-12-12

### Removed

- **The last five orphaned pages are redirects (#5).** At Don's call: `coffeecoach.html`, `goals.html`
  and `ripen.html` (each only said the tool had been retired) and `old-home.html` (an unreachable
  archive) now land on the home page; `biblepics.html` lands on biblepics.faithbot.tools, where the
  nav and home card already go. Old links, bookmarks and QR codes keep working. `styles.css` and
  `tool-styles.css`, which only these pages loaded, are gone (about 18 KB), and `verify-site.py` no
  longer needs exemptions for `old-home.html`.

- **Dead CSS (#7).** 45 rules no page uses: the retired `.main-nav` and espresso `.tool-nav` navigations,
  the Buy Me a Coffee footers, unused card and spacing helpers, and an old subscribe button. Also
  `spanish-nav-override.css`, which nothing loaded. About 4.7 KB lighter
  (main-styles 10.1 → 8.2 KB, tool-styles 6.6 → 4.3 KB). Nothing looks different: 33 screenshots of the
  11 pages that load these sheets (desktop, phone, and the open phone menu), plus the blog and an
  article with the live Substack feed, are pixel-identical before and after. The stylesheets were
  never really overlapping (two of them share four rules), so there was nothing to merge.
  `styles.css` remains only for `old-home.html` and goes when that page does (#5).

- **The last three Chipp pages are retired (#34).** Chipp retired its legacy hosts in November, so
  `nxtgen-faithbot.html`, `spanish-alcanzar-a-las-naciones.html` and `youversion.html` showed an empty
  frame. Each is now a redirect stub: NxtGen FaithBot → `faithbot.html`, Alcanzar a las Naciones →
  `recursos-en-espanol.html`, YouVersion Plan Creator → the home page. No page embeds Chipp any more,
  and `verify-site.py` now holds the Chipp budget at 0.

## 2026-11-20

### Added
- **"Colabore con nosotros" on the Spanish hub** (`recursos-en-espanol.html`): the home page's support
  section, in Spanish, with an **Apoye este ministerio** button to the same IMB giving page. No sticky
  button; the page fits on one screen.

### Changed
- **Copiloto del Pastor moved off Chipp.** It now runs on the FaithBot engine at
  https://copiloto.faithbot.tools/ (Spanish, English, Portuguese; Google sign-in). The Spanish hub
  card links straight there in a new tab, like Bot de Fe. `spanish-copiloto-de-pastor.html` no longer
  iframes the Chipp bot. It is a redirect stub, so old links and QR codes still land in the right
  place. The card and the home page now use the app's name, "Copiloto del Pastor".
- **Recursos en Español cards show each app's own icon** instead of an emoji, matching the home
  page: Bot de Fe uses the FaithBot mark (`faithbot-logo.svg`), Alcanza a los Perdidos the Engage
  Lostness mark (`engage-lostness-logo.svg`), and Copiloto del Pastor a new `copiloto-logo.svg`: the
  FaithBot bubble and cross on a deeper green, with a gold open-Bible badge.

## 2026-11-08

### Changed
- **Subscribing is now easy to find.** `blog.html` opens with Substack's own sign-up form right
  under the header (type an email, done, no trip to Substack). The Innovation Substack card on
  the home page has a **Subscribe** button that jumps to it (`blog.html#subscribe`), and article
  pages show the same form in place of the old link button.
- **Article pages put the sign-up form at the top**, above the article, instead of at the end.

### Fixed
- **`blog.html` scrolls like a normal page again.** The article area was locked to the window
  height and scrolled inside itself, and sat under a 64px empty band. Both were left over from
  the old fixed nav. The inner scroller also made the `#subscribe` jump overshoot past the form.
- **Claude Code Training card** now shows the Claude logo (`docs/claude-code-logo.svg`, the
  official Claude symbol) instead of the 🧠 emoji.
- **Copilot Training card** now shows the Microsoft Copilot logo (`docs/copilot-logo.svg`, the
  current full-color mark) instead of the 🚀 emoji.
- **Every app card now shows that app's own icon** instead of an emoji: FaithBot, Engage
  Lostness, BiblePics, Bible Coding, Check My Story and PhD Workspace. Christian Games shows both
  The Great Pursuit and TOLD icons side by side. Each icon is a copy of the app's own favicon
  (`docs/*-logo.svg`, plus `phd-workspace-logo.png`, which has no SVG). Don's Blog and Recursos en
  Español keep their emoji, since neither has a logo.
- **"Don's Blog" is now "Innovation Substack"** on its home-page card and on `blog.html` and
  `post.html`. The card shows the Substack logo (`docs/substack-logo.svg`).
- **Recursos en Español card** has its own icon (`docs/recursos-logo.svg`): a globe with an
  "ES" speech bubble, in the site's navy and teal. That replaces the last emoji on the home page.
- **"Subscribe on Substack" on `blog.html` opens the subscribe form** (`/subscribe`) instead of
  the Substack home page, matching the button on `post.html`.

## 2026-11-06

### Added
- **Two training cards on the home page**, after PhD Workspace: **Claude Code Training**
  (https://claudecode.donbarger.com, an 11-lesson curriculum) and **Copilot Training**
  (https://copilot.donbarger.com, hands-on Microsoft Copilot training). Both open in a new tab.

### Changed
- The FaithBot v3 announcement now says more than **2,500,000 users** (was 2,000,000).

## 2026-11-05

### Changed
- The PhD Workspace card links to its new address, https://phdworkspace.com (phd.donbarger.com now redirects there).

### Added
- **Two new home-page cards**, after Christian Games: **Bible Coding**
  (https://biblecoding.net, a tool for Sign Language Bible Translation) and **PhD Workspace**
  (https://phd.donbarger.com, helps PhD students track their research). Both open in a new tab.
- **Contact page** (`contact.html`): name, email and message, posted to the new
  `faithbot-contact` service at contact.faithbot.tools, which emails it to innovation@imb.org
  with Reply-To set to the visitor. Inline validation, a honeypot field, and a fallback
  message naming the address if sending fails. The footer CONTACT US button now opens this
  page instead of a `mailto:` link, which did nothing for visitors without a desktop mail app.
- Privacy Policy: the contact form and Resend are now listed under what we collect and who
  processes it; section 10 points at the form. Last-updated date bumped.
- **CONTACT US button in the home-page footer.** An outlined white button above the
  Privacy / Terms links, opening a `mailto:innovation@imb.org`.

## 2026-09-01

### Changed
- **One Inter weight-set across the site** (#6). Pages requested three different sets
  (`400;500;600;700`, `400;600;700`, `300;400;500;600;700;800`), so different pages pulled
  different font files instead of sharing one cached request. All 13 live pages that use Inter
  now request `400;500;600;700`, and a ninth CI check keeps it that way.

  Chosen from what is actually used, not by picking the middle option: 500, 600 and 700 are
  used 9, 75 and 17 times. The two outliers turned out not to be Inter problems at all —
  `font-weight: 300` is a **Merriweather** weight in `post-styles.css` (post.html legitimately
  uses a serif body, and keeps its Merriweather request), and `font-weight: 800` lives in
  `styles.css`, which only `old-home.html` loads. That page is exempt: it is unreachable,
  nothing links to it, and standardising it would drop its one 800 heading for no benefit.

- **The site now lives in `docs/`, which is the web root.** `source_dir` was `/`, so every
  tracked file was fetchable at faithbot.tools — `README.md`, `SBOM.md`, `CHANGELOG.md` and
  `.github/verify-site.py` all returned 200. DigitalOcean `source_dir` and the GitHub Pages
  source both point at `/docs` now, and those four all return **404** on both live URLs.

  `/docs` specifically because GitHub Pages only accepts `/` or `/docs`, and Pages is staying
  (#8). Done in two steps — `docs/` added as a copy first, root removed only after both
  platforms were confirmed serving from it — so the site was never down. Safe to relocate at
  all because every link is relative with no absolute `/...` paths.

  Two traps found doing it, both now in the README:
  - **Setting the Pages source does not trigger a rebuild.** The API accepted `/docs` and
    reported `status: built`, but the live artifact still came from the root until a build was
    forced with `POST /pages/builds`.
  - **`docs/` was a byte-identical copy of the root, so most checks could not tell them
    apart.** "index.html is 200 with the right nav" was true either way. The only
    discriminating probe is `/docs/index.html` returning 404.

### Fixed
- **The "identical" nav was not identical.** Scoping `site-nav.css` under `.site-nav` was
  not enough: `tool-styles.css` defines *bare* `.nav-links { flex: 1; justify-content:
  center }` and `.nav-link { padding: .5rem .875rem; border-radius: 6px }`, which still
  match inside `.site-nav` and were never reset. So on its ten pages the nav rendered
  stretched, centred and pill-padded, while elsewhere it was flush right. Measured in the
  browser: `flex-grow: 1`, `justify-content: center`, `padding: 8px 14px`.
  Phase 1 was verified on markup only, which could not see this.
- **The Chipp check had a blind spot.** It grepped `chipp.ai` and reported 4 embeds. Chipp is
  also reachable through `*.faithbot.io` vanity domains that 308 into `/w/chat/<Bot>-<id>/`,
  and `youversion.html` embeds `youversionplan.faithbot.io`. The real count was 5. The check
  now matches both and the budget is 5.

### Changed
- **Logo now uses the right asset for each background.** The single logo file was a white
  wordmark on a baked-in navy plate (60% of the image), so it read as a navy sticker on the
  white nav bar and only looked correct on the navy hero. Replaced with two plate-free
  variants generated from the `CLAUDE.md` canonical master (navy on transparent, 5.72:1):
  `imb-innovation-logo-navy.png` for the light nav bar and
  `imb-innovation-logo-white.png` (white knockout) for the navy hero. Both 1201×210, which
  is the size `CLAUDE.md` prescribes for a nav bar and covers the 200px hero too.
  Verified in the browser rather than assumed.

### Fixed (dead embeds)
- **`goals.html`, `ripen.html` and `coffeecoach.html` embedded hosts that no longer exist.**
  `goals1`/`ripen1`/`coffeecoach.donbarger.com` have no DNS record, no Caddy vhost among the
  45 on the shared droplet, no systemd unit and no DigitalOcean app. All three rendered an
  empty grey frame with no error. Each now shows a short retirement notice with a link to the
  current tools, keeping the shared nav.

  Deliberately not deleted and not silently redirected: nothing links to these pages, so the
  only arrivals are old links and printed QR codes, and those people asked for that tool
  specifically.

### Previously known broken (now fixed above — was #5)
- `goals.html`, `ripen.html` and `coffeecoach.html` embed `goals1.donbarger.com`,
  `ripen1.donbarger.com` and `coffeecoach.donbarger.com`. **None of those hosts resolve in
  DNS.** All three pages are live and render an empty grey frame. They are unreachable from
  the nav, so nobody arrives except by old link or QR code.

### Noted
- The nav logo asset is a white wordmark on a **baked-in navy plate** (60% of the image), so
  on the white nav bar it reads as a navy sticker. It looks correct only on the navy hero,
  where the plate blends in. `CLAUDE.md` specifies a navy-on-transparent master and says not
  to put a box or pill behind the mark. Pre-existing — the pixels are identical before and
  after the 2026-08-31 downscale.

---

## 2026-08-31

### Changed
- **The 17 `engage-*.html` stubs now carry their worldview across.** They already
  redirected to www.engagelostness.com, but every one landed on the bare root, so
  someone who clicked "Engage Muslims" got a cold picker asking who they'd like to
  practise with. Each now deep-links to the audience it used to embed
  (`?worldview=muslims`). Three are not one-to-one: `engage-turks` and
  `engage-latin-american-catholics` were folded into a parent worldview's region
  and carry `&region=` as well, and `engage-postmoderns` points at `secular` —
  that worldview was renamed *and* rewritten on the other side.
  Generated from `spec/wrapper-redirects.mjs` in `donbarger/engage-lostness-v3`
  by `scripts/write-wrappers.mjs`, so the mapping lives in one place and is
  covered by a test there; a worldview renamed over there would otherwise orphan
  a printed QR code here in silence.
  `rel=canonical` deliberately stays on the bare app root: seventeen stubs
  pointing into one single-page app should consolidate onto one canonical URL,
  not declare seventeen query-string variants of the same document.

### Fixed
- **`verify-site.py` stub-integrity check** adjusted for the above, keeping every
  bug it was written to catch. meta-refresh and `location.replace` must still
  agree **exactly** — they are the two things that actually navigate, and a
  disagreement lands JS-off and JS-on visitors in different places. `canonical`
  is now compared ignoring the query string, so it still fails on a wrong scheme,
  host or path. Verified by reintroducing all three bug classes.
  The check also has to unescape the two HTML attributes but *not* the JavaScript
  string literal: `html.unescape` applies the legacy no-semicolon rule, so
  `&region=` in a bare string silently becomes `®ion=`.

### Removed
- **"Other Languages" retired.** Dropped from the site nav on every page, and
  `other-languages.html` is now a redirect stub to the FaithBot engine. The page
  was a grid of one card per language, from when each language was its own bot;
  FaithBot v3 handles 50+ languages behind a single picker.
  The 21 `lang-*.html` stubs are **kept** — each carries a `?lang=` code that
  printed QR codes and bookmarks still point at.
- **Buy Me a Coffee button removed** from all pages (`coffeecoach`, `goals`,
  `nxtgen-faithbot`, `ripen`, `youversion`, `old-home`, and the retired
  `other-languages`).
- **The espresso "coffee" nav identity** is gone from 10 pages, replaced by the
  shared IMB Innovation bar.

### Changed
- **One navigation on every page** (#3): FaithBot · Engage Lostness · Bible Pics ·
  Blog. The site previously had three different answers to "where am I?" — a white
  IMB bar on 3 pages, a dark espresso bar on 10, and no bar at all on `index.html`
  and four others. New self-contained `site-nav.css`, `position: sticky` so no page
  needs a content offset.
- **Spanish hubs collapsed to one** (#4). `recursos-en-espanol.html` is canonical;
  `lang-spanish.html` redirects to it. The two carried identical card sets and had
  to be edited in tandem.
- **Spanish lede** on `recursos-en-espanol.html` now reads "Herramientas impulsadas
  por IA para la fe, el ministerio y el alcance. Recursos diseñados para el mundo
  hispanohablante."
- **Nav logo downscaled**: 7392×1920 / 621K → 808×210 / 37K, ~94% off every page
  load. Aspect ratio and lockup unchanged.
- **Copiloto de Pastor restored** as a third card on the Spanish hub.
- **Engage Lostness card named in Spanish** — "Alcanza a los Perdidos". The app has
  no Spanish name of its own, so this was coined to match the site's imperative
  naming pattern.

### Fixed
- **`spanish-bot-de-fé.html` was committed under two Unicode spellings of "é"** (#2). Both
  blobs were byte-identical, and no `href` in any commit ever used the NFD spelling — it was
  an upload artifact from 2026-01-18. The NFD entry is removed; the NFC one, which every link
  has always pointed at, stays. CI now has a check to stop it recurring.
  (Note for anyone repeating this: `core.precomposeunicode=true` rewrites an NFD path argument
  to NFC, so `git rm` on the NFD path removes the *NFC* entry. Disable it for that one command.)
- Malformed nav markup in `other-languages.html` — a stray `</a>`, a duplicated
  nav link outside the container, and an unbalanced `</div>`.

### Added
- **CI** (`.github/workflows/ci.yml` + `.github/verify-site.py`) — seven static-site
  checks on push and pull request, each guarding a bug class that has actually shipped
  here. Every check was verified by deliberately breaking the thing it guards and
  watching it go red. Note CI does *not* gate the deploy: `deploy_on_push` publishes
  regardless.
- **`SBOM.md`** — no build or runtime dependencies; documents the four third-party
  origins the browser contacts (GA, Google Fonts, chipp.ai, rss2json).
- **Branch protection on `main`**, so CI actually gates the deploy. Until now
  `deploy_on_push` published the instant a push landed, red CI or not. `main` now
  requires the `verify` check, blocks force-pushes and deletions, and sets
  `enforce_admins: true` — so it applies to everyone, including repo admins.

  **Direct pushes to `main` no longer work. Every change goes via a pull request.**
  Verified by attempting a direct push and confirming it was rejected, rather than
  trusting the settings. To lift it in an emergency:
  `gh api -X DELETE repos/donbarger/faithbot/branches/main/protection`.
- **Eighth CI check: duplicate Unicode filenames**, unblocked by the #2 fix below. It
  can only observe a duplicate on a normalisation-sensitive filesystem, so it is
  meaningful on the Linux runner and vacuous on macOS.

### Documentation
- **Discovered a second live copy of the site**: GitHub Pages is still enabled and
  publishes to `https://donbarger.github.io/faithbot/` on every push. The old README's
  "Platform: GitHub Pages" line was not stale as assumed — it was incomplete. Both are
  real. Now documented.
- `README.md` rewritten. The previous version described GitHub Pages deployment,
  `chat.faithbot.io` iframes, and a live Engage Lostness hub — none of which had
  been true for some time.
- Added this changelog.

---

## 2026-08-30

### Changed
- **Engage Lostness moved off this site.** `engage-lostness.html` and all 17
  worldview card pages became redirect stubs to `www.engagelostness.com`. The nav
  tab and home-page card link straight out. This retired the last 5 English Chipp
  embeds.
- **Spanish worldview pages retired**: the 10 `spanish-*` worldview pages became
  redirect stubs to `www.engagelostness.com/?lang=es`.
- **Spanish hub cut to its essentials** — from 13 cards to a focused set linking
  directly out, with no redirect-stub hop.

---

## Earlier

- All 20 language pages and Bot de Fé redirect to FaithBot v3 with `?lang=<code>`,
  retiring the `*.faithbot.io` Chipp vanity domains.
- Site moved to DigitalOcean App Platform with `deploy_on_push` (the README long
  claimed GitHub Pages).
- FaithBot v3 announced on the home page: 50+ languages.
