# Changelog

Notable changes to StudyAI, newest first. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)
and the version numbers follow [Semantic Versioning](https://semver.org/). Below 1.0.0 a minor version may change
behaviour or the stored data format; the entry for that version will say so and say what to do first (normally:
export a backup).

## [0.1.0]

The first version with a number. Until now the project was published as the `main` branch only; this version names
that state so it can be referred to, cited and compared with later ones. Its date is the date of the `v0.1.0` tag.
Longer notes: [docs/release-notes-v0.1.0.md](docs/release-notes-v0.1.0.md).

### What it contains

- **PowerPoint reader.** Reads `.pptx`, `.pptm`, `.ppsx` and `.potx` files in the browser: text, tables, charts,
  SmartArt, speaker notes and equations (converted to LaTeX and drawn with KaTeX). An extraction report says what was
  and was not understood, and pictures whose words cannot be extracted are flagged so the words can be typed in.
- **Slide beside text.** Each slide is drawn next to the text extracted from it, with search across all lectures.
- **Study tools.** Flashcards with FSRS spaced repetition, notes, practice exams with marking points, progress, and
  a backup ZIP of the whole library with restore.
- **Checks on generated material.** Every quote in a study pack is looked up on the slide it cites, and exam questions
  are checked on the device before anything can be approved.
- **Optional AI tutor.** A Cloudflare Worker and Durable Object that the user deploys with their own Gemini key,
  reachable only with the owner's key, behind a budget guard that switches AI off when a limit, price or billing fact
  is unclear ([docs/FINANCIAL-SAFETY.md](docs/FINANCIAL-SAFETY.md)). The study features work without it.
- **Study packs without an API.** The `lecture-pack` skill and the command-line tool in this repository.
- **Static demo build.** `pnpm build:demo` builds a copy with an invented sample course and no AI client in the
  bundle ([docs/DEMO.md](docs/DEMO.md)).
- **Security properties** as listed in [SECURITY.md](SECURITY.md): local storage only, no third-party requests, a
  Content-Security-Policy limited to the app's own origin, and limits on hostile ZIP and XML input.

### Security

- Dependencies updated to the first releases that fix six advisories published between 2026-11-10 and 2026-12-15:
  `react-router` 8.5.1 (GHSA-2rq8-3rm6-2w8f, GHSA-qhgm-jj2j-75wj) and `fast-xml-parser` 5.12.1 (GHSA-7cfw-w2rf-f3jc,
  GHSA-474x-hrwr-fgx4), which are in the app; `ws` 8.23 (GHSA-37g9-w4hg-h9qr) and `semver` 7.8.6
  (GHSA-rfgr-cjwv-66j6), which are only in development tools. `pnpm audit` reports no known vulnerability again.
- `vite` 8.3.7 (GHSA-p4f5-76q4-ffq7, critical, published 2026-12-16): a development server reachable over the
  network allowed remote code execution. Vite builds the app and serves it during development; it is not part of
  the built app.

### Fixed

- The slide viewer counts every arrow-key press and every click on the previous and next buttons. Presses that came
  faster than the page was redrawn were lost: three quick presses of the right arrow could end on slide 2.
- Markdown tables (notes from slides, drafted comparison cards, the tutor's context) keep a cell that holds `\|` in
  one column: backslashes in cells are now escaped as well as pipes.
- The developer scripts `owner-keygen` and `scan-secrets` no longer check a file and then use it in a separate step.

### Added

- `pnpm test:coverage`, a coverage report of `src/` and `worker/` by the unit and integration tests, also printed in CI.
- This changelog, release notes and release steps ([docs/RELEASING.md](docs/RELEASING.md)), a citation file, a code of
  conduct, an OpenSSF Scorecard workflow and Dependabot configuration.

### Not in this version

- No hosted service: there is no account, no sync between devices and no shared deployment.
- No packaged download or container image. The supported ways to run it are the ones in the README: from source
  with `pnpm dev` or `pnpm preview`, or your own Cloudflare deployment.
- Old `.ppt` files are not read; save them as `.pptx` first.

[0.1.0]: https://github.com/zuhairhalawa/studyai/releases/tag/v0.1.0
