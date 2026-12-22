# Acta-Three

A quiet place in the day, and a front door to the L.O.R.E. Cairns — the Acta
Diurna app, built fresh as its own repository in **SHA-256**. Land on a short
excerpt from the archive, fetch another, keep it privately, or write a stone of
your own. Planning, Paths onward, and a Campfire sit alongside it. English is the
default interface, with Swedish one click away.

It is static and build-free: plain HTML, CSS and ES modules, with no framework,
no dependencies and no server. Everything a visitor keeps stays in that
browser's `localStorage`; nothing is sent anywhere.

*Written 2026-12-22 as a new repository; verified against the code on that day.*

*(Dated 2026-12-22, later the same day: three more pages joined the app — a public
log viewer, a composer, and the notice a writer consents to before offering
anything. They sit beside the private screens and never touch the pile's keys;
[docs/public-logs.md](docs/public-logs.md) describes them. The paths listed above
are the private app screens only.)*

## Where it comes from

- **Acta Diurna** — the live app visitors land on, published at
  <https://hybertius.github.io/Acta-Diurna/>; source at
  <https://github.com/hybertius/Acta-Diurna>. Git SHA-1.
- **Acta-Diurnas** — the first sibling variant, at
  <https://hybertius.github.io/Acta-Diurnas/>; source at
  <https://github.com/hybertius/Acta-Diurnas>. Git SHA-1.
- **Acta-Three** — this repository,
  <https://github.com/hybertius/Acta-Three>. Git **SHA-256**.

Its starting code was taken from `Acta-Diurna` at commit `8c11594`, copied as
files rather than as git history — git cannot move commits between repositories
that use different hash algorithms. It began here as a single fresh commit. The
interface name, `<title>` and locale strings say Acta-Three.

## What is different here

- **SHA-256 object format.** Object IDs are 64 hex characters rather than 40.
  Check a local copy with `git rev-parse --show-object-format` and a repository
  on GitHub with `gh api repos/OWNER/REPO/hash-algorithm` — do not judge by
  object ID length. A repository's hash algorithm cannot be changed after it is
  created on GitHub.
- **It cannot push or fetch to or from a SHA-1 repository.** Git refuses with
  `fatal: mismatched algorithms`. To move work between Acta-Three and either
  sibling, carry patches instead of git history — for example
  `git format-patch -1 --stdout <commit> | git -C <other-checkout> am` — which
  brings the content over under a new commit hash. Plain `git diff` / `git apply`
  works for uncommitted changes too.
- **Its own `localStorage` keys.** Keys are prefixed `acta-three.` rather than
  `acta-diurna.` or `acta-diurnas.`, so piles kept here never mix with piles kept
  in a sibling app even if two variants are ever served from the same origin.
  The legacy migration key `training-planner.scheduled-activities.v1` is left as
  the other variants have it.
- **Backups still interchange.** Backup and writing-export format strings stay
  `acta-diurna-backup` and `acta-diurna-writing` on purpose, so a backup exported
  here imports in Acta Diurna and Acta-Diurnas and vice versa. They are format
  identifiers, not labels, and are asserted in tests.

## Running and checking

- Local preview: `python -m http.server 8000` from the repository root, then
  open `http://localhost:8000/src/`. Serve it over HTTP, not `file://` — a
  `file://` origin has separate storage from any server origin.
- Tests (Node 24, no install step):

  ```
  node --test tests/reliability.test.mjs
  node --test tests/stoneDrift.test.mjs
  node --test tests/goneSource.test.mjs
  ```

  *(Dated note, 2026-12-22, later the same day: five suites now —
  `tests/linkChain.test.mjs` and `tests/publicLogs.test.mjs` joined these, and the
  publish workflow runs the reliability and public-logs suites plus
  `node tools/verify-public-chain.mjs --release` before it packages anything.)*

## Publishing

Not published. This repository holds the code; it has no live Pages site.
Pushing to `master` never deploys anything. A manual-only workflow,
`.github/workflows/publish-static.yml`, is carried over from Acta Diurna, but
GitHub Pages is not enabled for this repository — starting that workflow by hand
would fail at the Pages steps unless Pages is first set up, which is a separate
decision for Sloth to make. `tools/prepare-static.mjs` can build the app-only
package locally at any time (`node tools/prepare-static.mjs` writes `dist/`).

*(Dated note, 2026-12-22, later the same day: Sloth asked to prepare Acta-Three for
publishing, and confirmed the public repo should be publishable. GitHub Pages is
now enabled on the repository with build source set to GitHub Actions. Pushing
still deploys nothing — the workflow runs only when started by hand on
`master` — and until that first run finishes green there is still no live site
at `https://hybertius.github.io/Acta-Three/`.)*

*(Dated note, 2026-12-22, later still: it **is live now**. Sloth gave the deploy
word and run `51032118395` on `6e69dc3` published it green; the address above
answers 200. Pushing still never deploys — publishing stays a hand-started run
on your word.)*

## Chain links — a base the other two can evolve from

*(Added 2026-12-22, Sloth and Qoder. Committed locally; not pushed to GitHub yet.)*

Git cannot share object ancestry between SHA-256 Acta-Three and SHA-1 Acta Diurna
/ Acta-Diurnas, and that wall runs both ways. So code versions and public log
entries share **one chain link format** carried explicitly with patches and
entries: a SHA-256 digest of the content, the digest of the previous link
(`prevSha256`), and an Ed25519 signature from a trusted signing key.

Verification is **public-only** — like checking a TPM's public attestations —
never decrypting, never loading private keys, never calling GnuPG. Sensitive
log text stays protected by GPG encryption; the chain proves integrity, order
and signer identity, not that content is non-sensitive.

- Spec: `docs/link-chain.md`
- Module (browser and Node via WebCrypto): `src/scripts/link-chain.js`
- Offline CLI (sign / verify / verify-patch / keygen outside repos): `tools/link-chain.mjs`
- Tests (including a real cross-format patch transfer between scratch SHA-256
  and SHA-1 git repos): `node --test tests/linkChain.test.mjs`
