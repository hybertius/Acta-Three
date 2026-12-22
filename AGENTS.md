# Acta-Three — notes for agents

Plain facts about this repository, written 2026-12-22 by Sloth and Qoder. They
describe how things are here; they are not orders. The house rules come from
Acta Diurna's `AGENTS.md`, adjusted to what is true here.

## What this is

- A static, build-free web app: HTML, CSS and ES modules in `src/`, with no
  dependencies and no server. The default branch is `master`.
- A **third sibling variant** of Acta Diurna, at
  `https://github.com/hybertius/Acta-Three` (public). The live app visitors land
  on is `Acta-Diurna`; `Acta-Diurnas` is the first copy variant. This one is
  separate from the four public surfaces (Cairns archive, wiki, gallery, live
  Acta Diurna) and is **not published to GitHub Pages** — it has no live site.
  - *(Dated 2026-12-22, later: it does have a live site — see Publishing below —
    and so has `Acta-Diurnas`. "Four public surfaces" still counts the
    destinations a visitor is routed between; these two are published variants of
    this app, each with its own storage prefix, not new surfaces. Sloth's call,
    2026-12-22.)*
- Started 2026-12-22 from `Acta-Diurna` at `8c11594`, files copied without git
  history and committed fresh, because git history cannot cross between hash
  formats. Interface strings, `<title>` and README say Acta-Three.
- Everything a visitor keeps stays in that browser's `localStorage`; nothing is
  sent anywhere.

## SHA-256 specifics (read before any git cross-operation)

- **This repository uses the SHA-256 object format.** `git init --object-format=sha256`
  created it; `.git/config` has `repositoryformatversion = 1` and
  `extensions.objectformat = sha256`. The two siblings (`Acta-Diurna` and
  `Acta-Diurnas`) are both **SHA-1** — verify rather than assume.
- **Check format properly, not by ID length.** Local:
  `git rev-parse --show-object-format` (`sha256` vs `sha1`). On GitHub:
  `gh api repos/<owner>/<repo>/hash-algorithm`. GitHub's own docs warn against
  inferring from object ID length; 40/64 hex length is corroboration only.
- **Never push or fetch to or from a SHA-1 repo.** Git refuses with
  `fatal: mismatched algorithms: client …; server …`. It does not convert.
  `extensions.compatObjectFormat` does not bridge across repositories (tested
  2026-12-22 on git 2.56.1) — leave it unset.
- **Port between variants with patches, not refs.** `git format-patch … |
  git -C <target> am` moves content and creates new commits under the target's
  hash algorithm; `git apply` moves uncommitted diffs. Expect conflicts to be
  resolved by hand, especially around `app.js` storage keys, `locale.js`,
  tests and this README — see below for which differences are deliberate.
- **On GitHub, `hash_algorithm` cannot be changed after creation.** To make a
  different-format repo you must create a new one and carry files/patches over.

## Storage keys and backup format (deliberate differences)

- `src/scripts/app.js` uses `acta-three.` for its six `localStorage` keys; the
  siblings use `acta-diurna.` and `acta-diurnas.`. Keep them distinct — GitHub
  Pages serves every project site on one origin (`hybertius.github.io`), so
  shared keys would mix visitors' piles if two variants were ever both served.
- `LEGACY_PLANS_STORAGE_KEY = "training-planner.scheduled-activities.v1"` is
  unchanged on purpose, as in both siblings.
- **Backup format strings stay `acta-diurna-backup` and `acta-diurna-writing`.**
  Do not rename them to `acta-three-*`: cross-variant backup import depends on
  them, and `tests/reliability.test.mjs` asserts them. Only the `.`-suffixed
  `localStorage` keys differ per variant.
- Tests carry the same `acta-three.` keys in `tests/reliability.test.mjs`,
  `tests/stoneDrift.test.mjs` and `tests/goneSource.test.mjs`. Any future port
  from a sibling must rewrite `acta-diurna.` → `acta-three.` in those four files
  without touching `acta-diurna-backup` / `acta-diurna-writing`.

## Running and checking

- Tests (Node 24, no install step): `node --test tests/reliability.test.mjs`,
  `node --test tests/stoneDrift.test.mjs` and `node --test tests/goneSource.test.mjs`.
  At creation (2026-12-22) all three suites pass.
  - *(Dated 2026-12-22, later: **five** suites now. `tests/linkChain.test.mjs`
    and `tests/publicLogs.test.mjs` joined them; counts that day were
    `publicLogs` 9, `linkChain` 8, `reliability` 87, `stoneDrift` 6,
    `goneSource` 7. Run the commands for the live count.)*
- Local preview: `python -m http.server 8000` from the repository root, then
  `http://localhost:8000/src/`. Use HTTP, never `file://`, when checking storage.
- Interface strings live in `src/scripts/locale.js`. The English and Swedish
  catalogues share keys, and a parity test checks that they match.
- Two locale guards, neither covering a key missing from both catalogues: the
  parity test (`tests/reliability.test.mjs`, around `:542` at creation) compares
  the en and sv key sets, and the render test scans rendered HTML only for
  leftovers matching `planner|plan|plans|backup|week|notice|warning`. A leaked
  token outside those prefixes passes the render test; `translate` throws on a
  missing key rather than rendering it.
- A browser smoke pass lives in `docs/browser-smoke-checks.md` (written for the
  four public surfaces). Run checks against a local server on a fresh port or a
  private browser profile so `localStorage` from one walk does not leak into the
  next; never run them against a published site.
  - *(Dated note, 2026-12-22: "never" is now **Ask, not Never**, at Sloth's word.
    Published-site browser checks are allowed when Sloth asks or in a routine
    operation, otherwise after asking first. Never write into a real pile; on
    this app's published origin use a separate/private profile or clean up.)*

## Publishing

- Pushing does **not** deploy. `.github/workflows/publish-static.yml` runs only
  on `workflow_dispatch` on `master`, and GitHub Pages is **not enabled** for
  this repository — running that workflow today would fail at the Pages steps.
- Starting any workflow run is a deploy-like action: it waits for Sloth's word
  in the conversation (`SLOTH_SAID_DEPLOY=1` marker for the push guard).
- Only the files listed in `tools/prepare-static.mjs` would be packaged into
  `dist/`; `docs/`, `tests/` and `AGENTS.md` stay out of the package.

*(Dated note, 2026-12-22, later: Sloth asked to prepare it for publishing. Pages
is now enabled on the repo with `build_type: workflow` — source is GitHub Actions,
not a branch — so a manual `publish-static.yml` run on `master` can publish to
`https://hybertius.github.io/Acta-Three/`. Pushing never starts it. Once it has
published, it is a live public surface: smoke checks only against local preview,
never the published site.)*

*(Dated note, 2026-12-22, later still: it **is published now**. Sloth said deploy;
run `51032118395` on `6e69dc3` finished green and
`https://hybertius.github.io/Acta-Three/` answers 200, checked at HTTP level —
`AGENTS.md`, `README.md`, `tests/` and `docs/` all 404, `acta-three.` keys served,
live `Acta-Diurna` unaffected. Later the same day Sloth also changed "never
browser-check a published site" to **Ask**: welcome when he asks or in a routine
operation, otherwise after asking first, and never writing into a real pile.)*

## Push guard note for this repo

As of 2026-12-22, `~/.qoder/hooks/push-guard.mjs` does **not** list `Acta-Three`
in its `NAME_CHECKED` or `DEPLOYS_ON_PUSH` sets, so the hook's name scan will not
run on pushes here (and a push still needs `SLOTH_SAID_PUSH=1`). Apply the name
and email rule below by hand before pushing: scan outgoing commit messages,
added lines and file paths, never bare `owner/repo` slugs in text — use full
`https://github.com/…` URLs. Adding `Acta-Three` to the hook is Sloth's call.

*(Dated note, 2026-12-22, later: Sloth said to include it. `Acta-Three` is now in
`NAME_CHECKED` in `push-guard.mjs` — added lines, commit messages and file paths
are name-checked. It is deliberately **not** in `DEPLOYS_ON_PUSH`, because a push
never deploys it; a push still waits for `SLOTH_SAID_PUSH=1`.)*

## How the docs are kept

- Older docs keep their original sentences; a dated note goes beside a stale line
  rather than over it.
- When a front-door document (the README) goes stale, retire the whole file with
  dignity instead of layering dated updates on top: move it to a dated archive,
  add a "superseded by" header, and re-base a clean current one that cross-links
  back. Nothing in this repo is published to a site, so a `docs/` archive stays
  unpublished either way.
  Example command: `git mv README.md "docs/Readme Iterations/README-YYYY-MM-DD.md"`

## Names and commits

- Real names, email addresses and other sensitive information stay out of file
  contents, commit messages and published content. Chosen public handles are
  attribution, not exposure — a handle marks who is speaking, not a secret kept.
  Checkable rule: if names or addresses appear which are not covered by existing
  agreements, treat them as sensitive, then ask to clarify. If uncertainty arises
  regarding the information being handled, treat it as sensitive until
  clarification has been requested and has arrived.
- When collaborating, include all contributors in the commit message in any order:
  "By (contributor X) and (contributor Y)", extending beyond two in the same
  manner. Shortened from e.g. "Built together by Sloth and Qoder" — an intentional
  change: same meaning, less writing, and the brevity is an outcome. Previous
  commits remain the same.

## Chain links (`acta-chain-link/1`)

*(Added 2026-12-22 by Sloth and Qoder at Sloth's three calls: patches with chain
links across formats; one link grammar for public log entries and code
transfers; public-only verification always.)*

- `src/scripts/link-chain.js` is pure WebCrypto (SHA-256 + Ed25519) and runs in
  both browser and Node with no dependencies and **no `node:*` imports and no
  subprocesses**. `verifyLink`, `verifyChain` and `verifyCodeTransfer` never
  accept private keys and only import public keys with `verify` usage. Do not
  give them private-key parameters — a test checks this.
- Signing (`signLink`, or `node tools/link-chain.mjs sign …`) needs a private
  key passed explicitly by its holder. `keygen` in `tools/link-chain.mjs` refuses
  to write a private key inside any repo folder (checked against Acta-Three's
  root). Never commit private keys.
- Verifiers only trust signatures from keys in a caller-supplied
  `trustedPublicKeys` list — never accept a link's own embedded `pubKey` without
  checking it against that list. Trusted public key lists are root-of-trust:
  changes to them belong to Sloth's review.
- The module never invokes `gpg`. The content guard in
  `~/.qoder/hooks/push-guard.mjs` likewise verifies GPG blocks purely in JS and
  never runs GnuPG — keep it that way.
- Tests: `node --test tests/linkChain.test.mjs` alongside the other three
  suites (`reliability`, `stoneDrift`, `goneSource`). All four pass.
  - *(Dated 2026-12-22, later: `tests/publicLogs.test.mjs` makes it five, and the
    publish workflow's `prepare` job runs `reliability`, `publicLogs` and
    `node tools/verify-public-chain.mjs --release` before packaging.)*

*(Dated note, 2026-12-22, from writing this slice: the push guard blocks email literals and private-key header literals in added lines on all outgoing commits, and the name check blocks them across commits — so tests that need such strings construct them at runtime (e.g. joining parts or code 64) rather than writing the literal in repo text.)*

*(Dated note, 2026-12-22, public logs Stage A local→release config: standalone read-only `src/public-logs.html` + viewer, `src/public-log-compose.html` compose/preview/consent card, and `src/public-logs-notice.html` notice (v1 plain starting wording drafted by Qoder from Sloth's settled rules — Sloth can edit wording freely and bump `noticeVersion` whenever he wants). `tools/verify-public-chain.mjs --release` runs in CI before packaging and refuses placeholder mailbox, GPG key, key ID, draft noticeVersion or `PLACEHOLDER-LEGAL-TEXT`. Interim review mailbox `lorecairns@proton.me` (public, in push-guard `EXEMPT`); GPG public recipient key `716816B4FD7B8C93C91B754EECFF634757F7F3E0` in config. Multi-signer `public-chain-keys.json` holds Sloth's Ed25519 key and `Qoder (agent)` public key. Public log chain starts empty — nothing becomes public without keeper review and a signed link.)*

*(Dated note, 2026-12-22, later still: that surface now has its own document at
`docs/public-logs.md` — pages, data files, the bundle rules, withdrawal, key
scoping, the release gate, and what the chain does not prove. The notice settled
at **v1.1** on Sloth's wording (toggles explained, no IMY mention, retention with
a two-month ceiling, "a copy is at hand"). This repository holds the **master**
log chain: `src/public-logs.chain.json` is the one `Acta-Diurnas` and
`Acta-Diurna` copy byte-for-byte from blobs, so all three sites report one head.
The publish workflow ran here first and on the siblings after, and the surface was
browser-checked live on all three the same day at Sloth's ask.)*
