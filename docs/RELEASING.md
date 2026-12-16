# Releasing StudyAI

A release is a Git tag `vX.Y.Z` on `main` and a GitHub release made from it. Nothing is published to a package
registry: StudyAI is run from source or from your own Cloudflare deployment.

## 1. Check `main`

On a clean clone of `main`, with Chrome installed:

```bash
pnpm install --frozen-lockfile
pnpm check            # types, Worker types, unit tests and the browser tests
pnpm test:coverage    # note the coverage summary for the release notes if it changed much
pnpm scan:secrets
pnpm check:attribution
pnpm audit
pnpm build && pnpm build:demo
```

Every command must pass. The browser tests are not part of the pull request checks, so this is where they gate a
release. A failing browser test is investigated, not skipped or loosened.

## 2. Prepare the release commit (through a pull request)

1. Set `version` in `package.json` and in `CITATION.cff`.
2. Write the entry in `CHANGELOG.md` (what changed, anything that needs a backup first) and the longer notes in
   `docs/release-notes-vX.Y.Z.md`. Links in the notes are absolute (`https://github.com/zuhairhalawa/studyai/blob/vX.Y.Z/...`)
   because the notes become the body of the GitHub release, where relative links do not resolve.
3. If a newer advisory appeared, update the dependency first (`pnpm audit`).
4. Merge, and wait for the `CI` and `Security` workflows to pass on `main`.

## 3. Archive on Zenodo (once, before the first release that should get a DOI)

Zenodo archives only the releases made after the repository is switched on there. Sign in at <https://zenodo.org>
with GitHub, open **GitHub** in the account menu, press **Sync now** and switch `zuhairhalawa/studyai` on. Zenodo then
reads `CITATION.cff` and archives each new release with its own DOI.

## 4. Tag and release

```bash
git switch main && git pull --ff-only
git tag -a v0.1.0 -m "StudyAI 0.1.0"          # use -s instead of -a to sign the tag, if you have a signing key
git push origin v0.1.0
gh release create v0.1.0 --title "StudyAI 0.1.0" --notes-file docs/release-notes-v0.1.0.md --verify-tag
```

## 5. After the release

- If Zenodo archived it, add the DOI to `CITATION.cff` (`doi:` and an `identifiers` entry) and a DOI badge to the README
  in the next pull request. The concept DOI (all versions) is the stable one to show; the version DOI is the one to cite
  for a specific result.
- Supported versions in `SECURITY.md` are "the latest release and `main`"; nothing else needs changing there.
- The public demo (`.github/workflows/demo.yml`) is published only by starting that workflow by hand.
