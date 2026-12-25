# Acta-Three

A quiet place in the day, and a front door to the L.O.R.E. Cairns — the Acta
Diurna app, built fresh as its own repository in **SHA-256** and published at
<https://hybertius.github.io/Acta-Three/>. Land on a short excerpt from the
archive, fetch another, keep it privately, or write a stone of your own.
Planning, Paths onward, and a Campfire sit alongside it. Three more pages sit
beside those private screens and never touch the pile's keys: a public log
viewer, a composer, and the notice a writer consents to before offering
anything. English is the default interface, with Swedish one click away.

It is static and build-free: plain HTML, CSS and ES modules, with no framework,
no dependencies and no server. Everything a visitor keeps stays in that
browser's `localStorage`; nothing is sent anywhere.

Keeping a stone saves it in this browser. The public log composer keeps a
separate draft. If you choose to offer an entry, you send it for review through
your own mail app — and opening the mail app leaves the draft here until you
clear it.

*Re-based 2026-12-26. The previous front door is retired to
[docs/Readme Iterations/README-2026-12-26.md](docs/Readme%20Iterations/README-2026-12-26.md),
which keeps every dated turn exactly as it was written, including the answers
that were later superseded. This file is the current answer only.*

## The three copies

| Local folder | Published path | Pile key prefix | Role |
| --- | --- | --- | --- |
| `Acta-Diurna` | `/Acta-Diurna/` | `acta-diurna.` | Where the Gallery and the Wiki invite a reader to keep stones |
| `Acta Diurnas` | `/Acta-Diurnas/` | `acta-diurnas.` | Independently published copy, with the primary app as upstream |
| `Acta-Three` | `/Acta-Three/` | `acta-three.` | Independently published copy holding the master public log chain |

The prefixes keep three piles separate on one shared Pages origin
(`hybertius.github.io`). The backup format is the same across all three, so a
backup exported in one copy imports in the others. A visitor who wants to carry
stones across downloads a backup where they kept them, opens it in the other
version, and chooses what to restore.

Maintainers start public log updates here and carry them to the other two
copies, which hold byte-identical copies of the chain so all three published
sites report one head.

## What a kept stone tells you

A kept stone remembers the words you saw that day. The app compares those saved
words against the excerpts bundled into **this copy** of Acta — three local
landings, not a live connection to the archive — and the note you see follows
from that comparison:

- **The page has changed since you kept this** means this copy carries different
  words for the same excerpt. A keeper may have reworded the archive page; the
  excerpt may also simply have rotated out of this copy and back in with new
  wording. Your words stay as you kept them.
- **The page this came from is no longer in the archive** means this copy no
  longer carries that landing at all. The stone keeps its words and shows the
  note beside them; the rest of the pile, saving and backups carry on.

Only a stone whose stored shape is broken stops the pile from reading.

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
- **Its own `localStorage` keys**, prefixed `acta-three.`. The legacy migration
  key `training-planner.scheduled-activities.v1` is left as the other variants
  have it.
- **Backups still interchange.** The backup and writing-export format strings
  stay `acta-diurna-backup` and `acta-diurna-writing` on purpose, so a backup
  exported here imports in Acta Diurna and Acta-Diurnas and vice versa. They are
  format identifiers, not labels, and tests assert them.

Its starting code was taken from `Acta-Diurna` at commit `8c11594`, copied as
files rather than as git history, because git cannot move commits between
repositories that use different hash algorithms. It began here as a single fresh
commit. The interface name, `<title>` and locale strings say Acta-Three.

## Running and checking

- Local preview: `python -m http.server 8000` from the repository root, then
  open `http://localhost:8000/src/`. Serve it over HTTP, not `file://` — a
  `file://` origin has separate storage from any server origin.
- Five test suites, Node 24, no install step. Run them for the live count rather
  than trusting a number written here:

  ```
  node --test tests/reliability.test.mjs
  node --test tests/stoneDrift.test.mjs
  node --test tests/goneSource.test.mjs
  node --test tests/linkChain.test.mjs
  node --test tests/publicLogs.test.mjs
  ```

- `node tools/prepare-static.mjs` writes the app-only package to `dist/` at any
  time. Only the files listed inside it are published; `docs/`, `tests/` and
  `AGENTS.md` stay in the repository.

## Publishing

**Published.** <https://hybertius.github.io/Acta-Three/> is live. GitHub Pages is
enabled on the repository with its build source set to GitHub Actions, and
`.github/workflows/publish-static.yml` runs only when started by hand on
`master`. Pushing never deploys anything, and starting a run is a deploy-like
act that waits for Sloth's word.

The publish job runs the reliability and public-logs suites plus
`node tools/verify-public-chain.mjs --release` before it packages anything. That
last check refuses a placeholder mailbox, a placeholder GPG key, a draft
`noticeVersion`, or a notice still carrying placeholder legal text.

Start the run from inside this checkout, not the primary one, so it publishes
<https://hybertius.github.io/Acta-Three/>:

```
gh workflow run publish-static.yml --ref master
```

The Gallery and the Wiki deploy on pushes to `main`. Each Acta release is a
hand-started run on `master`. That difference is deliberate and is the reason a
push to any of the three Acta repositories changes nothing a visitor sees.

## Chain links

Git cannot share object ancestry between SHA-256 Acta-Three and SHA-1 Acta
Diurna / Acta-Diurnas, and that wall runs both ways. So code versions and public
log entries share **one chain link format**, carried explicitly with patches and
entries: a SHA-256 digest of the content, the digest of the previous link
(`prevSha256`), and an Ed25519 signature from a trusted signing key.

Verification is **public-only** — like checking a TPM's public attestations —
never decrypting, never loading private keys, never calling GnuPG. Sensitive log
text stays protected by GPG encryption; the chain proves integrity, order and
signer identity, not that content is non-sensitive.

This repository holds the **master** public log chain. The two siblings copy
`src/public-logs.chain.json` byte-for-byte from blob output, so all three sites
report one head. An edit to a chain belongs to the master; a sibling never
amends its own copy.

- Spec: `docs/link-chain.md`
- Module (browser and Node via WebCrypto): `src/scripts/link-chain.js`
- Offline CLI (sign / verify / verify-patch / keygen outside repos): `tools/link-chain.mjs`
- Tests, including a real cross-format patch transfer between scratch SHA-256
  and SHA-1 git repos: `node --test tests/linkChain.test.mjs`

## Where the reasoning lives

`AGENTS.md` at the repository root carries the plain facts an agent needs at
session start, including the SHA-256 cautions, the storage-key rules, the push
guard's behaviour here, and the dated notes on the public log surface and the
Harbour repository beside these surfaces. `docs/` keeps the mechanism documents
and the dated snapshots; older documents keep their original sentences, with a
dated note beside a stale line rather than over it.
