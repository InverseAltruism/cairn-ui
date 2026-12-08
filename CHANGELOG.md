# Changelog

## Unreleased

- Tests: `test/files.test.mjs` holds `avatar.css` to the class `avatar.js` writes, `fonts.css` to the first family of
  `--ui-font-sans` and `--ui-font-mono`, and `theme.d.ts` and `avatar.d.ts` to the names the scripts define. Lint: an
  empty block is an error, not a warning. AGENTS.md: the cross-repo standard and this repo's deviations from it, the
  explorer's fallback copy of the tokens as a third consumer, the release steps, and the `--ui-` namespace as a rule
  for consumers rather than a guarantee. No shipped file changes.
- CI runs both jobs on `ubuntu-24.04`, not `ubuntu-latest`, as the other Cairn repos do. GitHub moved the latest image
  to 26.04, where playwright-core 1.60.0 cannot install its Chromium (the wallet's CI failed there on 2026-11-07); this
  repo's jobs install no Chromium, so the pin keeps them from changing under a commit. `test/ci-runner-image.test.mjs`
  refuses a `-latest` runner. No shipped file changes.
- README: the avatar is decoration, not an identity check (owner decision 2026-11-02): it carries about 8 perceptual
  bits, so two seeds can look alike, and the name or address printed beside it is the identity; the guarantee "identities
  differ" is removed and its test is renamed for what it checks (the spread over the circle and the arc). The contrast
  guarantee on the state tints is narrowed to what `test/palette.test.mjs` checks: muted text on a tint is not covered.
  No shipped file changes.
- Docs: the README and AGENTS.md list the pairs `test/palette.test.mjs` checks and the two it does not (muted text on a
  state tint, 3.92 to 5.22:1 with 9 of 18 pairs below 4.5; light `line-strong` on `sunken`, 2.90:1); `avatarHtml` needs
  `style-src 'unsafe-inline'`; the 0.4.0 entry says its two files are new. Tests: `fakePage` can throw on the read of
  `window.localStorage` itself, as a browser with site data blocked does, and the theme tests assert that the page still
  gets a theme. No shipped file changes.

## 0.4.0 (2026-10-26)

- The logos: `mark.svg`, the Cairn mark (a prompt, a cursor and four stones; ids `mark`, `mark-prompt`,
  `mark-cursor`, `mark-stone-0` to `mark-stone-3`; it sets no paint, so the consumer sets `fill: currentColor` on the `<svg>` that draws it),
  moved here from the site, where it was the site's own file and the wallet kept a second copy of its geometry; and
  `csd-logo.jpg`, the logo of the CSD coin (a white dot centred on black, 400 by 400), the owner's file byte for byte.
  The mark's geometry is unchanged; only its comment is new. Both files are new in `package.json` `files`; no existing
  shipped file changes. `test/mark.test.mjs` holds the mark to the elements, attributes, ids and box its consumers rely on.

## 0.3.0 (2026-10-25)

- The identity avatar (`avatar.js`, `avatar.css`, `avatar.d.ts`), the approved design's `.avatar`: a 32 px circle with a
  conic gradient from blue through violet and pink to peach, light and soft, edged by a hairline of the ink (8% black on
  light grounds, 8% white on dark ones). Each seed turns the gradient and picks its stretch of that hue arc; lightness
  and chroma stay in the design's band, and no stop is green or yellow. It replaces the site's and the wallet's two
  copies of the old dark linear gradient, which fell on olive greens for many names. It draws no letter. No existing
  file changes.

## 0.2.0 (2026-10-25)

- Five type steps between the scale's steps, named by their role in the approved design: `--ui-text-caption` (12px:
  subtitles, meta, action labels), `--ui-text-subhead` (15px: column and panel headings), `--ui-text-stat` (20px: stat
  values, detail titles), `--ui-text-title` (32px: page titles) and `--ui-text-figure` (40px: the one large figure of a
  view, such as a balance or a price). The consumers measured their pages against the design and found these sizes
  rounded to the nearest step; no existing token changes.

## 0.1.0 (2026-10-24)

First version.

- Tokens for the Stone palette in light and dark, the type scale, spacing, radii, motion and z-index, generated from
  `src/palette.mjs` into `tokens.css` as `--ui-*` properties.
- Geist and Geist Mono from the official v1.7.2 release, subset to Latin with every OpenType feature kept; a script
  rebuilds them byte for byte and CI checks it.
- `theme-init.js` (the theme before the first paint) and `theme.js` with `theme.css` (`window.CairnTheme`: the circle
  reveal from the pressed control, a crossfade under reduced motion, sync with the system and other tabs).
