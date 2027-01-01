# 1ucas.github.io

My personal page — [1ucas.github.io](https://1ucas.github.io)

A single static page: no framework, no build step. Served straight from `master`
by GitHub Pages.

## What's here

```
index.html                    the page
404.html                      not-found page
site.webmanifest              Home Screen name, launch URL, and display mode
apple-touch-icon.png          opaque 180×180 iPhone Home Screen icon
favicon.ico                   16/32/48px browser fallback
assets/
  styles.css                  design tokens + layout
  main.js                     theme switch, EN/PT-BR switch, contribution chart
  avatar.png                  portrait
  takonto.png, playlock.png   app icons for the two main apps
  routehub.png, agent-sync.png  icons for the AI projects
  routehub-control-center.webp  RouteHub screenshot
  indilo.png                  app icon
  ai-study-guide.webp         AI Study Guide screenshot
  culto-domestico.png         Play Store app icon on white, for the timeline
  pirates-game.webp           2014 screenshot of the first repo, for the timeline
  icons/                      original project logos and favicons for the cards
  horizon.webp                sunset band behind the contact section
  og.png                      social share card (1200×630)
  share-card.html             editable source for the share card
  icon.svg                    full-bleed source for the amber 1u mark
  icon-192.png, icon-512.png   regular and maskable manifest icons
  favicon.svg                 rounded browser version of the same mark
  art/                        generated artwork
    hero.webp                 backdrop behind the hero
    lost.webp                 404 backdrop
robots.txt, sitemap.xml
.nojekyll                     serve the files as-is, no Jekyll build
scripts/generate-brand-assets.cjs  optional artwork export tool
```

`.nojekyll` tells GitHub Pages to publish the directory exactly as committed
instead of running it through Jekyll. Nothing here needs a build step, and files
are served under the names they have in the repo.

The amber band under the hero introduces me through a small panel: each button is
a problem, each entry the project that solves it. The problem lives in `.itch-q`
inside its entry, and `main.js` builds the buttons from those, so adding one
means adding a single `.itch-item`. Without JS it is a plain list. Only personal
projects belong there, and nothing on the page should read as looking for work.

After that come my two main apps,
[**Takonto**](https://apps.apple.com/br/app/takonto/id6818135080) and
[**Playlock**](https://apps.apple.com/br/app/playlock/id6825380433). Next comes
**AI projects**: [**RouteHub**](https://github.com/1ucas/route-hub), with a
screenshot from its public site, and **Agent Sync**, which is not released yet.
Agent Sync's repository is private, so its card has no link. Then come
**Indilo**, **Mini Ping**, **Bolão da Mega** and **Food Racer**, followed by
open-source projects and experiments, and the timeline. Card actions sit at the
bottom so their links align across a row.

Card logos come from each project's existing app icon, favicon, or published
branding. Chordify and Excalitabs use their original README images, clipped in
CSS to show the brand mark. Food Racer uses its live website's app icon, and
Swinject uses its official GitHub organization avatar. All icons are served
locally.

## The timeline

A hand-curated list of projects, newest first, grouped by year. Each year is a
dot on one rail, with its projects beside it as tiles, up to four across. The
highlighted projects (RouteHub, Playlock, Takonto and Culto Doméstico) get a
card with their icon and a badge; the 2014 entry, the first repository on
record, gets a teal card with a screenshot of the game.

Entries are dated by different events, so the section makes no single claim
about what the date means:

- **Store apps**: release date on the App Store or Google Play.
- **Open-source repos**: creation date of the public repository.
- **Web products** (Mini Ping, Bolão da Mega, Food Racer): first commit, since
  their launch dates are not recorded here.
- **RouteHub**: first commit. **Agent Sync** is listed as *soon*.

Projects whose repositories are private link to their public website or store
listing, never to the repository. Agent Sync has neither yet, so it has no link.

## Design notes

Deep slate with a sunset amber accent. Dark by default, light on request,
following the system preference until the visitor picks a side; the choice
sticks in `localStorage`. The theme is resolved by a small inline script in
`<head>` so there is no flash on load, and the palette is also mirrored under
`prefers-color-scheme` so the page still themes correctly with JS disabled.

Every visible string is bilingual. English lives in the markup, Portuguese in a
`data-pt` attribute on the same element, and `main.js` swaps between them — the
same approach used in [ai-studies](https://github.com/1ucas/ai-studies). Adding
copy means writing both, on one line, or it silently stays English.

Colours are CSS custom properties defined once at the top of `styles.css`. The
contribution squares derive their five steps from `--accent` with `color-mix`,
so re-theming the accent re-themes the chart for free.

Both HTML pages version the stylesheet URL (and `index.html` its script) with the first 12 characters of its
SHA-256 hash. Whenever `styles.css` changes, update `?v=` in `index.html` and
`404.html` so a cached stylesheet cannot leave new markup without its styles.

## Sharing and iPhone Home Screen

Open Graph and Twitter cards share the same title, description, and 1200×630 PNG,
with image dimensions and accessible image descriptions. Profile metadata and
`ProfilePage`/`Person` structured data identify the author and his public profiles.
The image URL is versioned; bump its `?v=` in both tags when exporting new artwork
so sharing services can request a fresh image. Services may still cache the page.

The amber `1u` mark is used for favicons and Home Screen icons. The Apple icon is
an opaque, square 180×180 PNG; iOS supplies its rounded mask. The manifest's
192×192 and 512×512 PNGs keep the mark inside the maskable safe circle and use
the same full-bleed background.

On iPhone, open the site in Safari, choose **Share → Add to Home Screen**, leave
the name as **Lucas Maciel**, and tap **Add**. If shown, keep **Open as Web App**
enabled. The manifest launches `/` in standalone mode. This is an online
portfolio; there is no service worker or offline caching.

The optional artwork exporter uses Node.js with `sharp` and `playwright`, plus
Chromium (set `CHROMIUM_PATH` if needed). Run `node scripts/generate-brand-assets.cjs`
after editing `assets/icon.svg` or `assets/share-card.html`, then commit the
generated files. The card uses Liberation Sans/Mono when installed, with Arial
and monospace fallbacks. Publishing still serves the committed assets directly.

## The artwork

Everything in `art/`, plus `horizon.webp` and the background of `og.png`, was
generated locally with [Stable Diffusion Turbo](https://huggingface.co/stabilityai/sd-turbo)
— open weights, run on CPU, no external service. All of it is decorative.

The set holds together because every prompt shares one style prefix:

```
flat vector poster art, minimal geometric, deep navy blue and amber gold,
clean screen print, limited palette, no text, no letters, no people
```

with only the subject changing per image. Three seeds were rendered per prompt
and the best kept.

Worth knowing before regenerating: the model is far better at abstract pattern
than at literal objects, so prompts that name a *texture* beat prompts that name
a *thing*.

Project cards do not use generated art. Their previews (`.peek`) are text or
inline SVG showing what the project does, and AI Study Guide and RouteHub use
real screenshots, so they stay sharp on high-density screens.

## The stats section

The tiles are hand-counted from public repositories: 50 own repos (forks
excluded), 34 stars, and 12 years — the earliest commit is `pirates-game`'s
"Initial Commit", authored 2014-06-18. Note that predates the GitHub account
itself (created May 2016); that repository carries imported history, so go by
commit dates rather than by when the repo was created.

The contribution chart reads a year of daily levels baked into
`data-levels` / `data-counts` on `#chart-grid`, so it paints instantly, works
offline, and never depends on a third party to render. After painting, it asks
[github-contributions-api](https://github-contributions-api.jogruber.de) for
fresh numbers and redraws if it answers. If that request fails, the snapshot
simply stands — nothing breaks, the figures just age.

To re-bake the snapshot:

```bash
curl -s "https://github-contributions-api.jogruber.de/v4/1ucas?y=last" \
  | python3 -c "import json,sys; d=json.load(sys.stdin)['contributions']; \
print('start', d[0]['date']); \
print('levels', ''.join(str(x['level']) for x in d)); \
print('counts', ','.join(str(x['count']) for x in d))"
```

Then paste the three values into `data-start`, `data-levels` and `data-counts`.

## Running it locally

No toolchain. Open `index.html` in a browser, or serve the folder if you want
absolute paths (`/assets/...` in `404.html`) to resolve the same way they do in
production:

```bash
python3 -m http.server 8000
```

Then visit <http://localhost:8000>.
