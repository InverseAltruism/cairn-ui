# cairn-ui

> Briefing for coding agents and contributors. `CLAUDE.md` is a symlink to this file. `README.md` is for consumers.

The shared design parts of the Cairn site and the Cairn wallet: tokens for light and dark, the Geist fonts, the theme
switch, the identity avatar, the logos. Public, MIT for the code and SIL OFL 1.1 for the fonts; the logos are under
neither (README, "Licence and credits"). Consumers copy a pinned commit and
check each file's sha256; nothing is published to npm (`"private": true`).

## Cross-repo standard

This repo follows the maintainers' cross-repo engineering standard (a private document). The part that binds a
contributor here:

- One home per concept: every token value lives in `src/palette.mjs`, every shared file here; a consumer copies a
  pinned commit and never edits or re-declares what it copied.
- No empty `catch {}` (Biome's `noEmptyBlockStatements` at `error`); every catch states why it may swallow.
- Tests check behaviour at boundaries. A fix ships with a test that fails without it, plus an assertion that the
  honest path still passes. A skipped test names its reason and when it un-skips. `npm test` is offline and
  deterministic. No test reads another repo's working tree.
- Comments state constraints and non-obvious invariants, not history or audit IDs. Removing code needs the same
  evidence as adding it.
- Docs: this file holds what stays true (no version tables, no status snapshots; the version is in `package.json` and
  the tags). History goes to `CHANGELOG.md`. Dates are absolute, no em dashes.

Known deviations:

- The shipped files sit at the repo root and `src/` holds only the generator's inputs: every consumer path, both
  manifests and `fonts.css`'s relative URLs name the root, so they stay there.
- No TypeScript and no `typecheck` script: the shipped code is plain JavaScript; `theme.d.ts` and `avatar.d.ts` are
  held to the scripts by `test/files.test.mjs`.
- Nothing runs in a real browser here: the tests run the real scripts against stand-in globals. cairn and the wallet
  run the vendored files in Chromium in their own suites.

## Rules

- One source of values: every token lives in `src/palette.mjs`. `tokens.css` is generated (`npm run build`) and
  committed; never edit it by hand. Every token is `--ui-*`. The namespace is shared by rule, not enforced: consumers
  keep their own custom properties out of `--ui-`, and this repo uses three non-token names there (`--ui-reveal-x`,
  `--ui-reveal-y`, `--ui-avatar-size`).
- A colour change keeps `test/palette.test.mjs` green: every text role at 4.5:1 on `bg`, `surface` and `sunken` in both
  themes; on each state tint, its own state colour, `ink` and `ink-2` at 4.5:1; control boundaries and focus rings
  (`line-strong`, `ink`) at 3:1 on `bg` and `surface`. `muted` on a tint and `line-strong` on `sunken` are not checked
  (the README's "Guarantees and their tests" has their ratios). Do not weaken that test to pass a colour.
- Only what two or more repositories share belongs here. A component used by one surface stays in that surface.
- `avatar.js` is an ES module with no imports (the site imports it, the wallet bundles it); its output is numbers only.
- `theme-init.js` and `theme.js` are classic scripts with no imports: they run as they are in the site's pages
  (`script-src 'self'`) and in the extension. `theme.js` loads once (`window.CairnTheme` guard).
- The switch's timing is the motion tokens': `REVEAL_MS` and `EASE` in `theme.js` equal `--ui-dur-4` and `--ui-ease`,
  pinned by `test/theme.test.mjs`.
- `theme.css` scopes its root-snapshot rules to the switch's classes, so a page's own view transitions keep their
  animation (`test/files.test.mjs`).
- Fonts change only through `scripts/subset-fonts.sh`, from the release and tool versions it checks; CI's
  `fonts-reproduce` job rebuilds them and compares bytes. Never commit a font file from anywhere else.
- Every CI job runs on `ubuntu-24.04`, not a moving `-latest` image, as in the other Cairn repos: GitHub moved
  `ubuntu-latest` to 26.04, where playwright-core 1.60.0 cannot install its Chromium, and a moving image changes the
  toolchain under a job without a commit (`test/ci-runner-image.test.mjs`).
- Dependencies: one dev dependency (Biome), exact-pinned, frozen install from the committed lockfile. New versions wait
  14 days after publication.
- Docs and comments: no em dashes (`npm run check:dashes-paths`), plain prose, comments state constraints only.

## Commands

```bash
npm ci --ignore-scripts          # as CI installs
npm run build && npm run check:tokens
npm test
npm run lint
npm run check:dashes-paths
```

## Layout

| Path | Holds |
|---|---|
| `src/palette.mjs` | every value: colours per mode, contrast classes, tints, per-mode extras, the scale |
| `src/colour.mjs` | WCAG luminance, contrast, compositing |
| `src/tokens-css.mjs`, `scripts/build.mjs` | the generator and its writer/checker |
| `tokens.css`, `fonts.css`, `theme.css`, `theme-init.js`, `theme.js`, `theme.d.ts`, `fonts/` | what consumers copy (`package.json` `files`) |
| `avatar.js`, `avatar.css`, `avatar.d.ts` | the identity avatar (an ES module; the only colours outside the palette, in the design's hue arc, `test/avatar.test.mjs`) |
| `mark.svg`, `csd-logo.jpg` | the logos: the Cairn mark (its elements, attributes, part ids and box are the contract, `test/mark.test.mjs`; it sets no paint) and the CSD coin's logo (the owner's file as given) |
| `scripts/subset-fonts.sh` | the reproducible font subset |
| `test/` | `node --test`; `test/helpers/page.mjs` runs the real scripts in `node:vm` against stand-in browser globals |

## Consumers

- cairn (private): `public/ui/`, served to the site and, through the front door, to the explorer.
- cairn-wallet (public): vendored in `src/vendor/cairn-ui/` with a `PROVENANCE.json` (the commit and each file's
  sha256); its build copies the files to `dist/ui/` only when every byte matches.
- csd-indexer (public): `public/explorer.html` loads the `/ui/` files from the front door, each tagged `?v=<commit>`. For
  a direct hit on the indexer, where `/ui/*` answers 404, it keeps a light-only fallback copy of the tokens it reads
  (its own `@layer tokens` block; the font stacks differ on purpose, without Geist) and three motion values as script
  literals. A change to those values is also a change there.

A change here reaches a consumer only when that consumer re-vendors a new commit in its own reviewed PR.

## Releasing

1. Bump `version` in `package.json` and move the CHANGELOG's "Unreleased" entries under the new version and date.
2. Merge, then tag the merge commit `v<version>`: the commit the consumers will pin.
3. Re-vendor cairn and the wallet at that same commit, in one wave: cairn's `public/ui/` and the `cairnUi` row of
   `public/vendor/PROVENANCE.json` (checked by `scripts/check-vendor-fresh.mjs --thirdparty-fetch`), the wallet's
   `src/vendor/cairn-ui/` (`node scripts/check-ui-vendor.mjs --write <commit>`). Two consumers on different commits
   can draw two avatars for one name.
4. Update the `?v=` tag of every changed file in cairn's pages and in csd-indexer's `public/explorer.html`, and its
   fallback tokens when a token value changed.

`v0.4.0` tags `6fd589e`, a docs-only merge; both consumers pin its first parent, `786c5fb`. The 15 shipped files are
byte-identical in the two commits (only `AGENTS.md` and `README.md` differ), so the pin and the tag ship the same
bytes. From the next release, step 2 tags the commit the consumers pin.
