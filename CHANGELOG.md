## Unreleased
- eefd12b fix(deps): bump KaTeX to 0.19.0 and highlight.js to 11.12.0
- 5c14ecc fix(js): wrap unwrapped <pre> in .highlight before attaching copy button
- 06aeb41 docs(brand): add Lumenveil logo suite
- 502fcdc docs(brand): add GitHub Settings asset PNGs + maintenance note
- c30b003 chore(audit): apply code-audit fixes — refactor + docs
- 01fc644 docs(readme): add Changelog link, .embed-frame customization, Artalk placeholder warning

# Changelog

Detailed release notes per version live in `.release-notes/` (tracked from this
commit onward). This file gives a concise summary for quick scanning.

## v0.2.4 — 2026-12-27

**Highlights**
- `douban-card`: NeoDB cover resolution (downloaded and resized locally,
  `offline` / `HUGO_DOUBANCARD_OFFLINE` opt-out, medium icon fallback) and a
  redesigned card; attribution moved under the cover
- Gallery shortcode always-visible captions (`captions="A|B"`) with per-image
  `alt` text, plus spacing fixes for gallery and inline image captions
- Shared design-token palette (`tokens.json` → `tokens.generated.css` via
  `scripts/build-tokens.mjs`); light accent, ink scale and font stack aligned
  with hansen-web
- KaTeX 0.19.0 and highlight.js 11.12.0 CDN bumps
- CDN pin consistency checker plus a scheduled upstream-drift workflow and
  fault-injection tests
- CI matrix tracks the two most recent Hugo releases (0.170.0 and 0.170.1)
- README build badge replaced with a static `build` / `stopped` badge

**Bug fixes**
- Gallery caption gap and the 2em image margin under captioned items
- Inline image captions aligned with gallery caption styling
- Theme-only semantic tokens and the breakpoint / z-index scales moved inside
  `:root` so they apply

## v0.2.1 — 2026-08-27

**Highlights**
- Bilibili + YouTube embed shortcodes (privacy-enhanced, tracking-stripped,
  responsive 16:9)
- Inline image caption pill (centered, dark-glass backdrop-blur)
- `layouts/ja/single.html` for the JA section
- Post-meta layout restored (word count + page views + meta-pills)
- `lastmod` displays for freshly-published posts (ge instead of gt)

**Bug fixes**
- Archives meta-pills regression rolled back
- Caption pill selector rewritten to match actual Hugo output

## v0.2.0 — 2026-08-19

**Highlights**
- Categories alongside tags in article header (Chinese display via term
  lookup with `webdev → 建站` fallback)
- Per-page `cover` honored in `og:image` / `twitter:image`
- Cover-image caption gets a dark-glass pill wrapper
- Douban-card light-mode hover uses `--glass-bg-hover` token
- CSS re-split into 23 explicit component slices via `slice + resources.Concat`
- Friends page styling (5/4/3/2 col responsive grid, dashed empty state)
- Opt-in highlight.js with monokai for sites that want client-side highlighting

**Bug fixes**
- `Resources.GetMatch` for page-bundle covers in `og:image`
- `douban-card` selectors dropped during re-split restored
- Unused `chroma.css` removed from head bundle

## v0.1.x and earlier

See git tags (`git tag -l 'v0.1.*'`). Per-version notes were not formalised;
relevant work is visible in `git log --oneline` for those tags.
