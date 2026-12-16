# StudyAI 0.1.0

The first tagged version of StudyAI. Nothing was rewritten for it: it gives a version number to what the `main`
branch already did, plus dependency updates and project files (listed at the end).

StudyAI is a local-first study platform for university lectures. You drop in PowerPoint files, read them slide by
slide beside the text the app extracted, search everything, and study with spaced-repetition flashcards and practice
exams. Lectures and study data stay in your browser. An AI tutor is optional and runs only in a Cloudflare Worker that
you deploy yourself with your own key.

## Run it

Requirements: Node 22 or newer and pnpm 11.

```bash
git clone --branch v0.1.0 https://github.com/zuhairhalawa/studyai.git
cd studyai
pnpm install --frozen-lockfile
pnpm dev            # http://localhost:5173
```

`pnpm dev` is the development server. For the production build with its security headers, use `pnpm build` and then
`pnpm preview`. The optional AI tutor and your own deployment are described in the
[README](https://github.com/zuhairhalawa/studyai/blob/v0.1.0/README.md) and in
[docs/DEPLOY.md](https://github.com/zuhairhalawa/studyai/blob/v0.1.0/docs/DEPLOY.md).

## What is in it

- A PowerPoint reader for `.pptx`, `.pptm`, `.ppsx` and `.potx` that runs in the browser and reports what it could
  not understand.
- The slide drawn beside its extracted text, and search across all lectures.
- Flashcards with FSRS spaced repetition, notes, practice exams with marking points, and progress.
- Backup and restore of the whole library as one ZIP file.
- Study packs: generated cards and questions are imported only after every quote has been found on the slide it
  cites, and nothing is used until you approve it.
- An optional AI tutor behind an owner key and a fail-closed budget guard.
- A static demo build with an invented sample course and no AI client in it.

## Before you rely on it

- **Your library lives in one browser profile, for one address.** A different browser, profile or port is a different,
  empty library. Export a backup (Settings, *Backup and restore*) before you clear browser data or move devices.
- **Local data is not encrypted at rest.** Anyone with access to your browser profile can read it. See the "Out of
  scope" list in [SECURITY.md](https://github.com/zuhairhalawa/studyai/blob/v0.1.0/SECURITY.md).
- **Below 1.0.0 the stored format may change in a minor version.** The changelog will say so, and a backup made
  before updating is the way back.
- **The AI tutor sends the text you approve to Google's Gemini API** through your own Worker. On the free tier that
  content may be used by Google to improve its products, so send only material you are comfortable sharing.

## Changes since the last untagged commit

- Security: `react-router` 8.5.1 and `fast-xml-parser` 5.12.1 in the app, and `ws` 8.23 and `semver` 7.8.6 in the
  development tools, fix six advisories published between 2026-11-10 and 2026-12-15. The advisory numbers are in the
  [changelog](https://github.com/zuhairhalawa/studyai/blob/v0.1.0/CHANGELOG.md).
- Security: `vite` 8.3.7 fixes a critical advisory published on 2026-12-16 (GHSA-p4f5-76q4-ffq7): a development
  server reachable over the network allowed remote code execution. Vite is a development and build tool, not part of
  the built app.
- Fixed: quick arrow-key presses on the slide viewer were lost (three quick presses could end on slide 2), and a
  Markdown table cell holding `\|` was split in two.
- `pnpm test:coverage`, a coverage report of the unit and integration tests.
- New project files: `CHANGELOG.md`, `CITATION.cff`, `CODE_OF_CONDUCT.md`, `docs/RELEASING.md`, a Scorecard workflow
  and Dependabot configuration.

## How it was checked

The checks that run on every pull request: type checks for the app and the Worker, the unit and integration tests
with a coverage summary, the secret scan over the working tree and the whole history, the commit attribution check,
`pnpm audit`, and the production build. CodeQL runs on every push and weekly. The browser tests (`pnpm test:e2e`) are
not part of the pull request checks; they are run by hand before a release, as described in
[docs/RELEASING.md](https://github.com/zuhairhalawa/studyai/blob/v0.1.0/docs/RELEASING.md).

## Reporting problems

Bugs and requests: <https://github.com/zuhairhalawa/studyai/issues>. Suspected vulnerabilities: privately, as
described in [SECURITY.md](https://github.com/zuhairhalawa/studyai/blob/v0.1.0/SECURITY.md).
