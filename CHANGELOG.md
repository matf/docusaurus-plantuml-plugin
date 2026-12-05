# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.8.19] - 2026-12-05

### Changed

- Bump qs (#64)

## [1.8.18] - 2026-11-09

### Changed

- Bump the all group across 1 directory with 4 updates (#63)

## [1.8.17] - 2026-11-02

### Changed

- Bump the all-security group across 2 directories with 2 updates (#62)

## [1.8.16] - 2026-11-02

### Changed

- Bump the all group across 1 directory with 2 updates (#61)

## [1.8.15] - 2026-11-01

### Changed

- Bump the all-security group across 2 directories with 2 updates (#60)

## [1.8.14] - 2026-10-26

### Changed

- Bump the all group across 1 directory with 2 updates (#59)

### Fixed

- **The minimum-engine test no longer breaks on every `@plantuml/core` release.** It required
  the installed engine to equal the minimum supported version, so any newer engine failed it
  even though the plugin accepts it. It now checks that `package.json` declares that minimum
  as its floor.

## [1.8.13] - 2026-10-24

### Changed

- Bump qs (#58)

## [1.8.12] - 2026-10-24

### Changed

- Bump the all-security group across 2 directories with 2 updates (#57)

## [1.8.11] - 2026-10-24

### Changed

- Bump qs (#54)

## [1.8.10] - 2026-10-24

### Fixed

- **The package check no longer counts `CHANGELOG.md` toward the compiled-plugin size budget.**
  The changelog grows with every release, and the 1.8.9 entry alone pushed the package to
  448.1 KiB against the 448 KiB line, so 1.8.9 was tagged but never published to npm. Its
  changes ship in this release instead. The changelog still counts toward the overall package
  size budgets.

## [1.8.9] - 2026-10-22

### Changed

- Bump the all-security group across 2 directories with 11 updates (#53)

## [1.8.8] - 2026-10-19

### Changed

- Bump the all group across 1 directory with 13 updates (#51)

## [1.8.7] - 2026-10-19

### Changed

- Bump image-size from 2.0.2 to 2.0.4 in /examples/docusaurus in the all-security group (#47)
- **CI pins webpack to `<=5.111.0` for the oldest supported Docusaurus.** webpack 5.111.1 moved
  `lib/ContextReplacementPlugin.js` into `lib/context/`, and `@docusaurus/theme-classic` 3.5.x
  requires the old path, so the classic theme no longer loads on a 3.5 site built against a
  current webpack — with or without this plugin. Docusaurus 3.6.0 dropped that require, so the
  pin applies only to the 3.5.x job and the other jobs keep testing against the latest webpack.

## [1.8.6] - 2026-09-14

### Changed

- Bump the all group across 1 directory with 7 updates (#45)

## [1.8.5] - 2026-09-10

### Changed

- Bump the all-security group across 2 directories with 3 updates (#44)

## [1.8.4] - 2026-09-10

### Changed

- Bump the all-security group across 2 directories with 3 updates (#43)

## [1.8.3] - 2026-09-10

### Changed

- Bump the all-security group across 2 directories with 1 update (#41)

## [1.8.2] - 2026-09-10

### Changed

- **The maximize button is now the last one in the toolbar.** It used to sit in the middle of
  the row, which put the `✕` that closes the maximized view third from the right — behind the
  minimap and source toggles. It is the one control whose neighbours come and go, so in the
  middle it moved under the pointer between clicks. At the end of the row it holds still in
  every state. Nothing else moved, and no label, shortcut or `aria-*` attribute changed.

## [1.8.1] - 2026-09-08

### Changed

- Bump nanoid (#40)

## [1.8.0] - 2026-09-08

### Added

- **`maxSvgSize` — the diagram size ceiling is now a plugin option.** It defaults to `32768`
  points, exactly the value 1.7.0 applied, so nothing renders differently unless you change
  it. Raise it for a diagram that still does not fit, or set it to `0` to remove the check:

  ```ts
  {
    maxSvgSize: 65_536, // or 0 for no ceiling at all
  }
  ```

  It takes a non-negative integer and applies to PlantUML fences only — Graphviz keeps its own
  `graphviz.maxSourceBytes` guard. A negative value is rejected at build time rather than
  passed through, because the engine reads a negative as "unspecified" and would quietly fall
  back to its own 8192 default. See [Diagram size](README.md#diagram-size) and
  [ADR 0008](docs/adr/0008-configurable-max-svg-size.md).

### Changed

- **The engine is no longer patched.** 1.7.0 rewrote two literals in `@plantuml/core`'s
  minified bundle to raise a ceiling that had no option behind it. Upstream has since added
  one ([plantuml/plantuml#2832](https://github.com/plantuml/plantuml/issues/2832)), so the
  rewrite is gone and the vendored engine ships as published. The build no longer reads and
  rewrites 7 MB, and `.docusaurus/plantuml-engine/` is no longer generated — an existing one
  from 1.7.x is orphaned and can be deleted.
- **`@plantuml/core` now requires `>= 1.2026.8`**, the release that added `maxSvgSize`. An
  older engine ignores render options it does not know, which would leave `maxSvgSize` reading
  as honoured while the stock 4096-point ceiling refused large diagrams — so the build fails
  naming the installed version instead. If an override or a stale lockfile pins you below it,
  update `@plantuml/core`.
- **The runtime assets moved back to `assets/plantuml-client-<coreVersion>/`.** The
  `-max32768` segment existed to distinguish differently patched engines; with no patch it
  distinguishes nothing. The URL changes anyway because the engine version changes, so this
  costs no extra cache churn. The standard library is nested inside that directory and is
  re-downloaded once. No configuration changes.
- **`maxSvgSize` is part of the render cache key.** The ceiling can be lowered, and `session`
  cache entries outlive the rebuild that lowered it; without this a site that tightened the
  setting would keep serving readers the oversized diagram their tab had already cached.

### Fixed

- **An in-diagram link to a path the running build does not route no longer dead-ends on
  "Page not found".** Clicks used to go through the Docusaurus router whenever the target was
  same-origin. On a site published as several Docusaurus builds — one per product area, a docs
  build beside a marketing build, two builds joined by a reverse proxy — the bundles share an
  origin but each routes only its own subtree, so a link to a sibling build's page matched no
  route, rendered *this* build's `NotFound`, and never reached the server that could serve it.
  The tell was that reloading the same URL worked.

  The plugin now checks the running build's route table and pushes only what this build
  routes, handing anything else to the browser as a normal navigation. An unknown page inside
  a subtree this build owns still routes client-side, because its own 404 page is the right
  answer there. Single-build sites are unaffected. As a side benefit, `experimental_router:
  'hash'` — where a site-absolute link resolves to a path the router cannot push — now falls
  back to a native load instead of going nowhere.

## [1.7.1] - 2026-09-03

### Changed

- Bump the all-security group across 2 directories with 1 update (#37)

## [1.7.0] - 2026-09-02

### Added

- **Support for PlantUML diagrams up to 32768 points tall or wide, instead of 4096.** The
  bundled `@plantuml/core` refuses to serialize anything larger, reporting
  `Diagram too large for browser rendering: 278x5667 (max 4096)` — about forty stacked class
  boxes, which a real architecture diagram or release runbook passes without trying.

  It is not an SVG or a browser limit, and there is no engine option behind it:
  `renderToString` takes only `{dark}`. Nor is there a way around it from diagram source. The
  check reads the *pre-scale* dimensions, so `scale` does nothing; `skinparam dpi` does not
  move it; `left to right direction` only swaps which of the two numbers is too large. Only
  shrinking the layout by hand worked, which for a large diagram means drawing a different
  diagram.

  The plugin now rewrites that ceiling in the engine it serves. Diagrams that previously
  showed an error panel render normally, in both dimensions. The rewrite is two literal
  replacements whose occurrence counts are verified before either is applied, so a future
  `@plantuml/core` that changes shape fails the build naming the version rather than silently
  going unpatched — and the unit suite runs the patcher against the installed engine, so a
  dependency bump catches it here first. See
  [ADR 0007](docs/adr/0007-engine-size-ceiling-patch.md).

### Changed

- **The runtime assets moved to `assets/plantuml-client-<coreVersion>-max32768/`.** What is
  served is a patched engine, so a reader holding a cached copy of the unpatched one must not
  be handed it from the old URL. The standard library is nested inside that directory and is
  therefore re-downloaded once. No configuration changes.
- **A very large diagram is no longer refused quickly.** It renders instead, but the resulting
  SVG is parsed synchronously twice on its way in — once to detect engine error pictures, once
  by the sanitizer — so a diagram of many thousands of points can stall the tab briefly and may
  need `renderTimeoutMs` raised above its 20 s default. A very wide diagram is scaled down to
  the content column, which keeps the page layout intact but can leave it too small to read
  until it is zoomed or maximized.

## [1.6.3] - 2026-08-31

### Changed

- Bump the all group across 1 directory with 6 updates (#35)

## [1.6.2] - 2026-08-24

### Changed

- Bump the all group across 1 directory with 3 updates (#34)

## [1.6.1] - 2026-08-21

### Fixed

- **A diagram that fits can now be dragged around the space beside it.** The viewport has always
  shown a grab cursor, but content that fitted was pinned at the origin, so on anything short of
  a magnified diagram the cursor promised something that did not happen. It was most obvious
  maximized: a modest diagram is fitted into the top-left corner of the screen with room to
  spare, and none of that room could be used.

  `clampTransform` now bounds each axis by the empty space beside the picture,
  `viewport - content × scale`, instead of pinning content that fits at the origin. The diagram
  moves through that space and no further, so it can never leave the viewport, and a magnified
  one still cannot be dragged until an edge comes inside it. Axes stay independent, so a wide,
  short diagram pans sideways while moving only through what little vertical room it has, and
  **Reset** puts everything back.

  Note that *fitting* makes one axis flush with the screen by construction, so a freshly
  maximized diagram slides only along the other one. Zoom out a step and it moves both ways.

- **Dragging no longer marks the diagram's text.** `pointerdown` cannot `preventDefault()`
  without breaking focus, links and double-click, so the browser anchored a text selection on
  the first press — before the 3px drag threshold could tell a drag from a click. The labels
  flashed blue for the whole gesture, a drag past the frame kept extending the selection across
  the page, and it could not be cleared by clicking, because the click that ends a drag is the
  one the component swallows so a drag over a link does not follow it.

  The canvas inside a zoom viewport is now `user-select: none`, which removes the anchor rather
  than trying to undo its effects. The text stays reachable where it is actually read: the `</>`
  source view with Copy, the diagram search, and the browser's find-in-page. A diagram with
  `zoom=false` is not a drag surface and is untouched; a site that wants the selection back can
  say `[data-plantuml-diagram] svg {user-select: text}`.

## [1.6.0] - 2026-08-21

### Fixed

- **The zoom controls no longer cover the diagram.** The toolbar was painted over the frame's
  top-right corner and the minimap toggle over its bottom-left, so at 100% — the view a reader
  arrives at without touching anything — a sequence diagram's first participant and a graph's
  leftmost node were sitting underneath a row of buttons. No placement fixes that, because the
  picture is whatever shape its author drew.

  A zoomable diagram is now two stacked rows: every control in one row (search bar included),
  and the diagram beneath it. Nothing is painted over the picture at any zoom level; the frame
  is one button-bar row taller than before, which is the price of never covering the content.
  The control row is also the frame's **first** child in the DOM, so tab order follows what the
  reader sees. Maximizing uses the same two rows.

  The **minimap toggle has moved into the toolbar**, beside Maximize; it no longer has a row of
  its own beneath the diagram. The toolbar wraps rather than overflowing a narrow column. The
  minimap _panel_ still opens over the diagram's bottom-left corner — the reader opens it
  deliberately, closes it from its own ✕, and putting it opposite the toolbar keeps the control
  from covering the map. The source view's header no longer reserves a 12rem gutter for a
  toolbar that is no longer above it.

  Released as a **minor** rather than the patch these headings would normally derive: the
  rendered markup changed shape. The minimap's own bar element is gone, its toggle is a button
  inside the existing control group, and that group is now the frame's first child rather than
  its last. Site CSS or tests that reached for those positions need updating; the documented
  selectors — `[data-plantuml-diagram]`, `div[role="img"] > svg`, `[data-plantuml-zoom]` and the
  control group's accessible name — are all unchanged.

## [1.5.2] - 2026-08-20

### Changed

- **Development dependencies:** `jsdom` `26` → `29`, `@testing-library/jest-dom` `7.0.0` → `7.0.1`,
  `@testing-library/user-event` `14.6.3` → `14.6.5`, `@types/node` `26.1.2` → `26.2.0`, `globals`
  `17.9.0` → `17.11.0`, `typescript-eslint` `8.66.0` → `8.67.0`. No product code changed; all 651
  tests pass unchanged.

  jsdom 27 added `@exodus/bytes`, which needs `@noble/hashes` `^1.8.0 || ^2.0.0`, while
  `@docusaurus/core`'s dev server reaches `pkijs`, which pins that package to **exactly** `1.4.0`.
  npm 11 hoists `1.4.0` and leaves the tree invalid without saying so; npm 10 — what Node 20 and
  22 ship, and what CI therefore runs — correctly refuses the resulting lockfile with
  `Missing: @noble/hashes@2.3.0`. An `overrides` entry pins `@noble/hashes` to `^1.8.0`, which
  both consumers accept. Overrides apply only to this repository's own installs, never to a
  consumer's.

  `.github/dependabot.yml` now ignores **jsdom 30 and above**. jsdom 30 requires Node
  `^22.22.2 || ^24.15.0 || >=26.0.0`, dropping Node 20 outright, and the honest consequence of
  taking it would be raising this package's `engines.node`. That is not ours to raise:
  `@docusaurus/core` still declares `node: >=20.0` as of 3.10.2, and a plugin whose floor sits
  above its host's cannot be installed into a site Docusaurus itself supports. jsdom 29 still
  supports `^20.19.0`, which is what `.nvmrc` pins.

### Fixed

- **The Dependabot branch refresh no longer races GitHub.** It selected pull requests by
  `mergeStateStatus == "BEHIND"`, but GitHub recomputes that field asynchronously after a push to
  the base branch — on its first live run it reported nothing behind while two pull requests were
  ten commits behind. It now asks `compare` for `behind_by`, which is computed on demand.

- `actions/create-github-app-token` and `dependabot/fetch-metadata` were pinned at `v2`; both are
  at `v3`.

## [1.5.1] - 2026-08-20

### Changed

- **Dependency updates merge themselves, and releases are cut by CI rather than from a laptop.**
  Dependabot now opens **one** pull request a week for npm — covering the plugin and the example
  site together — and one for GitHub Actions. Minor and patch updates auto-merge once the new
  `CI complete` check is green; majors ride in the same pull request and are held for review with
  a comment naming what holds them.

  Every green `main` then runs `.github/workflows/release.yml`, which reads `## [Unreleased]` to
  decide the version (`### Removed` or `BREAKING` → major, `### Added` → minor, anything else →
  patch, empty → no release), bumps `package.json` and `package-lock.json`, closes the section
  into a dated one, and pushes the commit and the tag **atomically**. The old
  `npm version && git push --follow-tags` recipe could leave a tag pointing at a pre-rebase commit
  whenever a dependency pull request landed in between — and `verify:tag` could not see it,
  because the tag and `package.json` agreed. `publish.yml` now also creates the GitHub Release,
  after npm has accepted the publish. Recorded in
  [ADR 0006](docs/adr/0006-automated-release-from-changelog.md).

- `npm run sync:check` now also asserts that `package-lock.json`'s `version` fields match
  `package.json`, and `npm run sync:meta` fixes them. That drift had to be repaired by hand once
  already.

## [1.5.0] - 2026-08-14

### Added

- **Deep links *from* diagram nodes — including to diagrams on other pages.** A node can now
  carry a link to another diagram's deep link, and clicking it navigates there and focuses
  the target node: `component "Order Service" as ORDER_SVC
  [[/docs/orders#graph?highlight-node=ORDER_DETAIL_1]]` in PlantUML, or
  `orders [URL="/docs/orders#graph?highlight-node=ORDER_DETAIL_1"]` in Graphviz.

  For PlantUML this means the plugin now **synthesizes the anchors the bundled engine
  drops**: `[[url]]` on components, participants, C4 macros and relations is read back out
  of the fence source and wrapped around the rendered element — clickable,
  keyboard-focusable, marked `data-plantuml-diagram-link`, coloured with the site's link
  colour. Correlation runs on the alias the engine writes into `data-qualified-name`, with
  `data-source-line` as the fallback, so it survives `!include` — standard-library diagrams
  included, whose preprocessing shifts every line number. Synthesized hrefs pass a scheme
  allowlist; a link that cannot be correlated attaches to nothing. Links inside note bodies
  remain the engine's styled-but-inert text, and one link per source line is correlatable.

  Navigation is SPA-aware in both engines: in-diagram links to same-site URLs go through
  the Docusaurus router — no full page load — and site-absolute paths get the site's
  `baseUrl` exactly as markdown links do. External links and pure `#…` anchors stay native,
  and clicks that end a drag never navigate.

### Changed

- **The deep-link highlight is green, not red.** The focused-node colour was the theme's
  danger red, which reads as an error on a highlight that persists until the hash changes;
  it now defaults to the theme's success green. Sites can pick any colour by setting
  `--plantuml-focus-color` — the rule reads
  `var(--plantuml-focus-color, var(--ifm-color-success))`.

## [1.4.0] - 2026-08-13

### Added

- **A Fit control in the maximized view.** While a diagram fills the screen, one press
  returns it to the fitted scale — the whole diagram filling the screen, magnified or shrunk
  as the picture demands — after zooming or panning away from it. Maximizing itself now
  opens at that truly fitted scale too: the view's content measurement tracks the rendered
  picture rather than the full-width frame, which is also what tightens the minimap around
  the actual diagram. (The pan clamp deliberately keeps its old frame-wide bounds, so focal
  wheel zoom holds the point under the pointer exactly as before.) The button is
  deliberately absent from the inline toolbar, where the frame grows with the diagram and a
  fit would merely duplicate Reset; it sits between Reset and Maximize, is drawn as inline
  SVG like the rest of the toolbar, and carries `aria-label="Fit diagram to screen"`.

- **A minimap.** A new toggle in the bottom-left corner opens a small copy of the diagram
  with a rectangle marking what the viewport currently shows; pressing or dragging anywhere
  on the map centres the view there, so a single press doubles as "jump there". The map
  follows every zoom, pan and resize without re-rendering the figure — it subscribes to the
  same imperative transform writes the zoom hook itself uses — and works while maximized.
  The figure carries `data-plantuml-minimap-open="true"` while the map is up.

  The map is pointer-only and hidden from assistive technology on purpose: the real viewport
  is already keyboard-operable, so a second, duplicated view of the same diagram would add
  noise without adding a capability. Its close button stays outside the hidden subtree and
  remains focusable.

- **Search within a diagram.** The new lens button opens a search bar beside the toolbar: a
  case-insensitive substring search over the rendered SVG's text. Every match is marked with
  `data-plantuml-search-match` and highlighted from the stylesheet — the cached SVG string is
  never mutated — and the current match additionally carries `data-plantuml-search-current`.
  Enter and the chevron buttons step through the matches (Shift+Enter backwards), each step
  centres the view on its match at the current zoom level, and Escape or ✕ closes the bar
  and sweeps every highlight. The figure carries `data-plantuml-search-open="true"` while
  the bar is up.

- **Deep links into diagrams.** A URL hash of the form `#graph?highlight-node=REACTION_1234`
  focuses a node: every diagram on the page reacts - none needs an id of its own, and a
  diagram without the node does nothing - the page scrolls to the first matching figure, the
  node is marked with `data-plantuml-focused-node` and highlighted from the stylesheet, and
  a zoomable diagram snaps to 100% centred on it. The hash is watched through the router, so
  every kind of navigation reacts — pushed, replaced, popped and native `#…` clicks alike,
  including a `<Link>` navigation that *drops* the hash, which sweeps the highlight — and a
  `#graph?…` hash defeats lazy loading so below-the-fold targets still react.

  The identifier resolves through a ladder - explicit SVG `id` (Graphviz `node [id="…"]`),
  the PlantUML alias (`component "X" as REACTION_1234`, aliased notes included, via the
  `data-qualified-name` the engine writes into its SVG), a self-anchor link
  (Graphviz `URL="#graph?…"`, which doubles as the node's own permalink when clicked),
  Graphviz node names via their `<title>`, multiline labels with `%0A`-encoded newlines
  matched against consecutive text lines within one node's group, and finally a
  case-insensitive substring of a single line. The first level that matches wins, so a
  deterministic id always beats loose text matching.

  Alongside this, Graphviz author links are pinned by tests, and sanitization keeps
  `target="_top"` on links instead of silently dropping it. One engine limitation surfaced
  and is now documented: the bundled PlantUML engine renders `[[url]]` link text but emits
  no `<a>` elements, so PlantUML links are not clickable - which is why PlantUML deep-link
  ids ride on aliases rather than on links.

### Fixed

- **The rendered SVG is no longer re-parsed on every re-render under React 19.** React 19
  compares `dangerouslySetInnerHTML` by the wrapper object's identity rather than by its
  `__html` string, so the inline `{{__html: svg}}` literal made every state change — opening
  the source view, maximizing, a copy confirmation — throw away and re-parse the entire SVG
  subtree. The wrapper is now memoized per SVG string. This is also what makes the search's
  in-DOM highlights survive unrelated re-renders.

## [1.3.1]

### Fixed

- **The toolbar's controls are drawn rather than typed** ([#21]). `⛶` U+26F6 SQUARE FOUR
  CORNERS, the maximize icon, has no glyph in any font that ships with a stock Linux desktop,
  so that control rendered as an empty box for an entire platform's readers — on the demo site
  included. The other four only worked because DejaVu Sans happens to be installed, which a
  minimal container image or a locked-down desktop does not promise, so all of them are now
  inline SVG and the plugin depends on no font at all.

  The source toggle's `</>` went the same way. It is ASCII and never had the glyph problem, but
  left as text it would have been the one control still drawn in the page font, at a different
  weight and optical size from its neighbours.

  Nothing about the accessible surface changes: every button keeps its `aria-label`,
  `aria-pressed`, `aria-expanded` and `aria-controls`, and the icons are `aria-hidden`. The
  icons inherit `currentColor` and `1em`, so both colour modes and reader font scaling behave
  exactly as before, with no CSS change. The `Copy` text button and the `⚠` error glyph are
  unchanged.

  If you worked around this with a `font-family` override on `[class*='toolbarButton']`, it is
  now a harmless no-op and can be removed.

### Changed

- The example site records why its `onBrokenMarkdownLinks` stays at the top level rather than
  moving to `markdown.hooks`, where Docusaurus 3.9 put it: 3.5's `markdown` schema rejects the
  key outright, and CI builds that fixture against 3.5.2 — the oldest release this plugin's
  peer range claims.

[#21]: https://github.com/matf/docusaurus-plantuml-plugin/issues/21

## [1.3.0]

### Added

- **The PlantUML standard library.** `!include <C4/C4_Container>` now renders, with no
  configuration and nothing to install. Eight namespaces ship with the plugin — `c4`,
  `archimate`, `eip`, `k8s`, `kubernetes`, `azure`, `office` and `cloudinsight` — and a page
  downloads only the ones its diagrams actually include. A C4 page costs 29 KB gzipped; a page
  with no standard library include costs nothing.

  Four details are worth knowing:
  - **Bundles are served from your own `baseUrl`**, like every other asset. Left to itself the
    engine resolves a namespace against the *current page* — `/docs/architecture/c4.min.js` —
    which cannot exist, and pre-populating its global does not stop it. The plugin loads the
    bundle from the assets directory and then tells the engine the work is done. See
    [ADR 0005](docs/adr/0005-stdlib-bundles.md).
  - **Includes the library makes of itself are resolved too**, from an index built when the
    bundles are generated. `k8s/Common` needs `<c4/…>`, and the engine would only discover that
    mid-render, with no chance to fetch it.
  - **`!include <C4/C4_Container.puml>` works**, spelled with the extension. Upstream's own
    bundles cannot resolve that spelling, even though C4-PlantUML's documentation uses it.
  - **A missing namespace is explained, not dumped on the reader.** The panel names the
    namespace and the option that adds it, instead of PlantUML's grey "Fatal parsing error".

- `stdlib` plugin option: `stdlib: false` switches the feature off entirely; `stdlib.include`
  plus `stdlib.source` add namespaces from a `plantuml-stdlib` checkout — including the icon
  libraries that are far too large to vendor, such as `aws`, `ibm` and `tupadr3` — and
  `stdlib.namespaces` narrows what a build emits.
- `stdlib` error kind, for an include the site cannot resolve.
- `npm run stdlib:update`, which regenerates the vendored bundles from a pinned
  plantuml-stdlib commit. It is maintainer-only and never part of `npm run build`, so site
  builds stay offline and hermetic.
- `assets/stdlib/LICENSES.md`, recording the upstream project, version and licence of every
  vendored namespace. Namespaces whose upstream declares no licence are deliberately not
  vendored; `stdlib.include` remains available for anyone who wants them.

### Fixed

- **PlantUML's preprocessor failures are now reported as errors** rather than passed through as
  successfully rendered pictures. Calling a macro the included library does not define
  (`Function not found RelIndex`), naming a file that is not in a namespace
  (`cannot include <C4/C4_Nope>`) and an include that could not be resolved at all
  (`Fatal parsing error`) all produce an error card with no `Syntax Error?` marker on it, so
  the existing detection missed all three. They are the likeliest ways a standard library
  diagram goes wrong, which is how this surfaced. The panel shows the failure alone rather
  than the thousands of macro-expanded lines it is buried in.
- **Library files that are themselves whole `@startuml … @enduml` documents** are unwrapped when
  the bundle is generated, the way PlantUML's file-based `!include` does. The standard library
  lookup passes the markers through verbatim, and a nested `@startuml` fails the diagram — 81 of
  `cloudinsight`'s 83 sprite files are written that way, so the namespace was unusable without
  this. Files with more than one block are left alone.

### Changed

- A script asset that fails to load is now replaced rather than reused when a later diagram
  retries, so one flaky response no longer disables the engine — or a standard library
  namespace — for the rest of the page.
- The render cache key includes the standard library revision, so refreshing it cannot serve a
  picture rendered against the old one.
- The published package grows from 77 KB to ~776 KB packed (245 KB to ~3.2 MB unpacked); the
  difference is the vendored bundles. `verify-package.mjs` budgets them separately from the
  plugin's own code, which keeps its own 400 KB ceiling.

## [1.2.0]

### Added

- **A source view for every rendered diagram.** A `</>` control in the toolbar, beside the zoom
  buttons, **flips the frame**: the source takes the diagram's place, in the same box. A
  **Copy** button joins the same toolbar while the source is shown, so every control on a
  diagram lives in one place. Enabled by default; turn it off with
  `showSource: false`, or per fence with `showSource=false` in the metastring.

  Four details are deliberate:
  - **It shares the diagram's frame rather than sitting below it.** Below the diagram it had two
    failure modes: a diagram taller than the window pushed it off-screen, and while maximized it
    was painted behind the full-screen overlay. Sharing the frame removes both by construction.
  - **The diagram is hidden, not unmounted**, so the frame keeps its height — nothing on the page
    moves when you flip — and the reader's zoom and pan survive the round trip.
  - The copy result is announced through a `role="status"` region rather than by renaming the
    button, because a control whose accessible name changes is announced as a new control.
  - A failed copy says so. `navigator.clipboard` is undefined outside a secure context, which a
    docs site on plain HTTP genuinely is; the source is on screen either way, so the reader can
    select the text.

- `showSource` plugin option and the matching `showSource` / `showSource=false` fence flag.
- `data-plantuml-source-open="true"` on the `<figure>` while the source is shown, part of the
  documented `data-*` contract.

### Changed

- The zoom controls are hidden while the source is shown — they would act on a picture nobody
  can see. **Maximize stays**, because it sizes the frame the source is read in and removing it
  while maximized would leave Escape as the only way back out.

- With `zoom: false` the source control gets its own row after the diagram, since there is no
  zoom toolbar to join. `figure > div[role="img"]` remains the first child, so the shape the
  pre-zoom markup has always had is unchanged. Setting both `zoom: false` and
  `showSource: false` restores the bare markup exactly.

## [1.1.2]

### Fixed

- De-flaked the zoom test suite. `data-plantuml-status="ready"` is written during the render
  commit, but `useZoomPan` attaches its listeners and writes the initial transform from
  *passive* effects that React flushes afterwards. The shared `renderReady()` helper returned on
  the attribute alone, so a test could act on the viewport in between — a dispatched wheel event
  found no listener, and a zoom set before the reset effect ran was immediately overwritten.
  Both surfaced on CI as a scale stuck at 1, and one of them failed the `1.1.1` release build.
  The helper now also waits for the hook's inline transform, which only the hook ever writes.

### Changed

- Development dependencies: `vitest` and `@vitest/coverage-v8` `3` → `4`, and
  `@testing-library/jest-dom` `6` → `7`. No product code changed; all 433 tests and the
  coverage report pass unchanged.

- `.github/dependabot.yml` now ignores the majors that are blocked upstream rather than merely
  unreviewed, each with the reason and the condition for revisiting. Left un-ignored they
  produced a grouped pull request that could never go green, which hid the updates that *were*
  takeable:
  - **TypeScript 7** — typescript-eslint refuses to run against it
    ([typescript-eslint#10940](https://github.com/typescript-eslint/typescript-eslint/issues/10940)).
  - **ESLint 10** — `eslint-plugin-react@7.37.5`, the latest release, still caps its peer range
    at `^9.7`.
  - **eslint-plugin-react-hooks 7** — its React Compiler rules flag 15 places in `useZoomPan`
    that are the deliberate design recorded in
    [ADR 0003](docs/adr/0003-zoom-container-transform.md).

## [1.1.1]

### Security

- Added `overrides` pinning three transitively-installed packages to patched versions:
  `serialize-javascript` `>= 7.0.7` (RCE and denial-of-service advisories), `uuid` `>= 11.1.1`
  (missing buffer bounds check) and `esbuild` `>= 0.28.1` (development-server request
  handling). `npm audit` now reports no vulnerabilities.

  **This changes nothing for consumers of the package.** All three arrived through build-time
  tooling — `serialize-javascript` and `uuid` through the `@docusaurus/core` used to build the
  example site, `esbuild` through `tsup` — and none of them is part of what a reader's browser
  downloads. npm also ignores an `overrides` block declared by a dependency, so these apply
  only to this repository's own installs. The plugin's own `copy-webpack-plugin` dependency
  was already resolving a patched `serialize-javascript`.

## [1.1.0]

### Added

- **Graphviz/DOT diagrams.** `dot`, `graphviz` and `gv` fences are now laid out by Graphviz in
  the reader's browser and replaced with SVG, exactly as `plantuml` fences already were. Zoom
  and pan, lazy rendering, caching, sanitization, the accessible markup and the error panel are
  all shared with the PlantUML path.

  **This costs no additional bytes.** `@plantuml/core` already bundles `viz-global.js` — Viz.js
  containing Graphviz — because PlantUML needs it for its own layout, and the plugin has been
  emitting and loading it since `0.1.0`. Rendering DOT reuses that engine rather than adding a
  dependency. See [ADR 0004](docs/adr/0004-graphviz-engine-reuse.md).

- A `graphviz` option group: `enabled`, `languages`, `engine`, `allowEngineOverride`,
  `maxSourceBytes` and `transparentBackground`. Unknown keys inside it are rejected at build
  time, like unknown keys at the top level.

- Per-fence layout engine selection with `engine=neato` (or `circo`, `fdp`, `twopi`, `sfdp`,
  `osage`, `patchwork`, `nop`, `nop1`, `nop2`, `dot`) in the fence metastring. Disable with
  `graphviz.allowEngineOverride: false`.

- Two `data-*` attributes on the diagram `<figure>`: `data-diagram-engine`
  (`plantuml` | `graphviz`) and `data-diagram-layout` (the Graphviz layout engine, absent on
  PlantUML diagrams). Both are part of the documented public surface.

- `GraphvizOptions`, `ResolvedGraphvizOptions`, `GraphvizEngine`, `GRAPHVIZ_ENGINES` and
  `DEFAULT_GRAPHVIZ_OPTIONS` are exported from the package root.

### Changed

- **`dot`, `graphviz` and `gv` fences now render as diagrams instead of as code blocks.** This
  is the one behaviour change in this release. If you have such fences that are meant to stay
  code, set `graphviz: {enabled: false}` or narrow `graphviz.languages`.

- **The two runtimes are now loaded independently.** `viz-global.js` (~1.4 MB) and
  `plantuml.js` (~6.8 MB) previously shared one loader promise, so any diagram fetched both.
  They are now separate singletons, and a page with only DOT diagrams never downloads the
  PlantUML engine. Nothing changes for a PlantUML-only page: the same two files load in the
  same order from the same single `<script>` tag.

- The build now fails with an actionable message if the installed `@plantuml/core` is missing
  either runtime file, rather than letting a broken install reach a reader's browser as a
  runtime load failure.

- Progress text, the default accessible label and the error heading name the engine that is
  actually involved — "Loading Graphviz runtime…", "Graphviz diagram", "Error: Graphviz diagram
  could not be rendered".

- The missing-plugin-data error panel now says "Diagram plugin data is missing" rather than
  "PlantUML plugin data is missing", since it applies to both engines.

### Notes

- **Invalid DOT is reported with Graphviz's own diagnostic, including the line number** — for
  example `syntax error in line 3 near '}'`. PlantUML reports invalid diagrams by rendering an
  error picture, which the plugin has to detect heuristically
  ([ADR 0002](docs/adr/0002-render-to-string.md)); Graphviz returns structured errors, so the
  reader is told exactly what is wrong and where.

- **Graphviz diagrams are not re-rendered on a colour-mode toggle.** Graphviz has no dark
  theme, so rather than laying the graph out twice, the plugin renders on a transparent
  background and retargets Graphviz's default black strokes, fills and text at the page's text
  colour in CSS. Colours set in the DOT source always win, in both modes. As a result the
  colour mode is absent from the Graphviz cache key and a theme toggle does not disturb a
  reader's zoom.

- **`graphviz.maxSourceBytes` defaults to 100 000.** Graphviz lays out synchronously: a
  300-edge graph renders in ~26 ms, but a 3 000-edge graph takes ~2.25 s and visibly freezes the
  page. Oversized sources are refused with an explanatory panel, before the engine is even
  downloaded.

- Rendering remains 100% same-origin and client-side. No CDN, no rendering service, no
  `unsafe-eval`, and no Graphviz installation on the build machine or the reader's.

## [1.0.3]

### Security

- `copy-webpack-plugin` `12` → `14`, which moves the transitive `serialize-javascript`
  dependency to `7.0.7`. That closes a high-severity advisory (RCE via `RegExp.flags`) and a
  denial-of-service advisory in the version the plugin previously pulled in. The dependency is
  used at build time and never reaches a site visitor's browser.

### Changed

- `engines.node` is now `>= 20.9.0`, following `copy-webpack-plugin@14`. In practice this is
  not a restriction: the Node 20 LTS line begins at `20.9.0`, so any supported Node 20 already
  satisfies it.
- Development dependencies updated: `globals` `16` → `17`, `@types/node` `22` → `26`, and
  React `18` → `19` for the unit-test environment. The plugin still supports React 18 and 19;
  the example site continues to exercise React 18 end to end, so both are covered.
- GitHub Actions updated: `actions/checkout` `5` → `7`, `actions/setup-node` `5` → `7`,
  `actions/upload-artifact` `4` → `7`.

### Fixed

- Resets of the zoom view now have exactly one owner. The listener effect also reset on every
  re-attach, duplicating the effect keyed on the rendered picture; any re-attach for an
  unrelated reason would have silently discarded a zoom the reader had chosen.
- A unit test built a fake React element from its internal `$$typeof` symbol, which React 19
  renamed. It now uses a real element, so it no longer depends on React internals.
- The maximize round-trip test no longer assumes effect flush order, which made it flaky on
  CI. It asserts the same value, so a genuinely wrong transform still fails.

## [1.0.2]

### Fixed

- The zoom buttons and keyboard shortcuts now zoom about the viewport's top-left corner rather
  than its centre. A diagram that fits its viewport is left-aligned, so the empty space is to
  its right and below; zooming about the centre scaled that empty space and pushed the diagram
  off the top and left edges, most visibly on a maximized diagram. Wheel zoom continues to
  track the pointer.

## [1.0.1]

### Fixed

- Maximizing a diagram no longer uses the Fullscreen API. It took the whole browser window
  fullscreen in Firefox instead of presenting the diagram, and the `::backdrop` sits outside
  the fullscreened element, so the page showed through behind a diagram with a transparent
  background. The diagram now expands into an opaque in-page overlay that fills the browser
  viewport, closed with the same button or <kbd>Escape</kbd>.
- The maximize control is now available in every browser. It previously required
  `Element.requestFullscreen()` and was hidden where that is missing, notably iOS Safari.

### Added

- `data-plantuml-maximized` on the figure while a diagram fills the viewport.

### Changed

- The fourth toolbar button is labelled `Maximize diagram` (was `Toggle fullscreen`) and
  exposes `aria-pressed`. End-to-end tests selecting it by its accessible name need updating.

## [1.0.0]

First stable release. The public surface — plugin options, fence metadata flags, the `data-*`
attributes and the shape of the rendered markup — is now covered by semantic versioning.

### Added

- Zoom and pan for rendered diagrams: Ctrl + wheel (and trackpad pinch) zooms about the
  pointer, dragging pans, and a `role="group"` control toolbar offers zoom out, zoom in, reset
  and — where the browser supports it — fullscreen.
- Keyboard operation on a focusable viewport: `+`/`=`, `-`/`_`, `0`, arrow keys, and
  Shift + arrows to pan by most of the viewport. Modified keys are left to the browser, and
  `Tab` always escapes.
- `zoom` plugin option (default `true`) and a per-fence `zoom` / `zoom=false` metastring flag
  that overrides it for a single diagram.
- `data-plantuml-interactive` on the figure and `data-plantuml-zoom` on the viewport.
- `parseBooleanMeta()` for reading boolean flags from a fence metastring.

### Changed

- **Breaking: the rendered markup changed for zoomable diagrams.** With `zoom` enabled — the
  default — the `role="img"` container is wrapped by a viewport and a transform layer, and a
  control group is added beside it. Site CSS that targeted
  `[data-plantuml-diagram] > div[role="img"]` as a **direct child** must be updated;
  `div[role="img"] > svg` still holds. Setting `zoom: false` restores the `0.1.0` markup
  exactly.
- **Breaking: zoomable diagrams add keyboard tab stops.** A zoomable diagram contributes about
  four (the viewport and its buttons).
- Plain scrolling over a diagram is unaffected: only Ctrl + wheel zooms, and on touchscreens
  one finger still scrolls the page and two-finger pinch is still the browser's own page zoom.

### Fixed

- `configureWebpack` no longer throws on Docusaurus `3.5.x`, where `currentBundler` does not
  exist. That release line is now covered by the CI compatibility matrix.

## [0.1.0]

Initial release.

### Added

- Docusaurus 3 plugin that replaces `plantuml` and `puml` fenced code blocks with SVG
  diagrams rendered in the browser by `@plantuml/core`, with no Java runtime, no PlantUML
  or Kroki server, and no CDN.
- Runtime assets (`viz-global.js`, `plantuml.js`) copied into the site build under a
  version-namespaced, `baseUrl`-relative directory, on both the webpack and Rspack bundlers.
- `PlantUmlDiagram` theme component with idle, loading, rendering, ready and error states,
  `IntersectionObserver`-based lazy rendering, and a `<noscript>` source fallback.
- Light/dark rendering driven by the Docusaurus colour mode, with the colour mode folded
  into the cache key.
- Serialized module-level render queue so that multiple diagrams on one page cannot corrupt
  the engine's shared state.
- Rendered SVG output cached in memory or `sessionStorage` under a bounded, deterministic key.
- DOMPurify SVG sanitization enabled by default, with a documented `sanitizeSvg: false`
  opt-out.
- Plugin option validation that rejects unknown keys and out-of-range values at build time.

[Unreleased]: https://github.com/matf/docusaurus-plantuml-plugin/compare/v1.8.19...HEAD
[1.8.19]: https://github.com/matf/docusaurus-plantuml-plugin/compare/v1.8.18...v1.8.19
[1.8.18]: https://github.com/matf/docusaurus-plantuml-plugin/compare/v1.8.17...v1.8.18
[1.8.17]: https://github.com/matf/docusaurus-plantuml-plugin/compare/v1.8.16...v1.8.17
[1.8.16]: https://github.com/matf/docusaurus-plantuml-plugin/compare/v1.8.15...v1.8.16
[1.8.15]: https://github.com/matf/docusaurus-plantuml-plugin/compare/v1.8.14...v1.8.15
[1.8.14]: https://github.com/matf/docusaurus-plantuml-plugin/compare/v1.8.13...v1.8.14
[1.8.13]: https://github.com/matf/docusaurus-plantuml-plugin/compare/v1.8.12...v1.8.13
[1.8.12]: https://github.com/matf/docusaurus-plantuml-plugin/compare/v1.8.11...v1.8.12
[1.8.11]: https://github.com/matf/docusaurus-plantuml-plugin/compare/v1.8.10...v1.8.11
[1.8.10]: https://github.com/matf/docusaurus-plantuml-plugin/compare/v1.8.9...v1.8.10
[1.8.9]: https://github.com/matf/docusaurus-plantuml-plugin/compare/v1.8.8...v1.8.9
[1.8.8]: https://github.com/matf/docusaurus-plantuml-plugin/compare/v1.8.7...v1.8.8
[1.8.7]: https://github.com/matf/docusaurus-plantuml-plugin/compare/v1.8.6...v1.8.7
[1.8.6]: https://github.com/matf/docusaurus-plantuml-plugin/compare/v1.8.5...v1.8.6
[1.8.5]: https://github.com/matf/docusaurus-plantuml-plugin/compare/v1.8.4...v1.8.5
[1.8.4]: https://github.com/matf/docusaurus-plantuml-plugin/compare/v1.8.3...v1.8.4
[1.8.3]: https://github.com/matf/docusaurus-plantuml-plugin/compare/v1.8.2...v1.8.3
[1.8.2]: https://github.com/matf/docusaurus-plantuml-plugin/compare/v1.8.1...v1.8.2
[1.8.1]: https://github.com/matf/docusaurus-plantuml-plugin/compare/v1.8.0...v1.8.1
[1.8.0]: https://github.com/matf/docusaurus-plantuml-plugin/compare/v1.7.1...v1.8.0
[1.7.1]: https://github.com/matf/docusaurus-plantuml-plugin/compare/v1.7.0...v1.7.1
[1.7.0]: https://github.com/matf/docusaurus-plantuml-plugin/compare/v1.6.3...v1.7.0
[1.6.3]: https://github.com/matf/docusaurus-plantuml-plugin/compare/v1.6.2...v1.6.3
[1.6.2]: https://github.com/matf/docusaurus-plantuml-plugin/compare/v1.6.1...v1.6.2
[1.6.1]: https://github.com/matf/docusaurus-plantuml-plugin/compare/v1.6.0...v1.6.1
[1.6.0]: https://github.com/matf/docusaurus-plantuml-plugin/compare/v1.5.2...v1.6.0
[1.5.2]: https://github.com/matf/docusaurus-plantuml-plugin/compare/v1.5.1...v1.5.2
[1.5.1]: https://github.com/matf/docusaurus-plantuml-plugin/compare/v1.5.0...v1.5.1
[1.5.0]: https://github.com/matf/docusaurus-plantuml-plugin/compare/v1.4.0...v1.5.0
[1.4.0]: https://github.com/matf/docusaurus-plantuml-plugin/compare/v1.3.1...v1.4.0
[1.3.1]: https://github.com/matf/docusaurus-plantuml-plugin/compare/v1.3.0...v1.3.1
[1.3.0]: https://github.com/matf/docusaurus-plantuml-plugin/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/matf/docusaurus-plantuml-plugin/compare/v1.1.2...v1.2.0
[1.1.2]: https://github.com/matf/docusaurus-plantuml-plugin/compare/v1.1.1...v1.1.2
[1.1.1]: https://github.com/matf/docusaurus-plantuml-plugin/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/matf/docusaurus-plantuml-plugin/compare/v1.0.3...v1.1.0
[1.0.3]: https://github.com/matf/docusaurus-plantuml-plugin/compare/v1.0.2...v1.0.3
[1.0.2]: https://github.com/matf/docusaurus-plantuml-plugin/compare/v1.0.1...v1.0.2
[1.0.1]: https://github.com/matf/docusaurus-plantuml-plugin/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/matf/docusaurus-plantuml-plugin/compare/v0.1.0...v1.0.0
[0.1.0]: https://github.com/matf/docusaurus-plantuml-plugin/releases/tag/v0.1.0
