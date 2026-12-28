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
- Starting any workflow run is a deploy-like action: it waits for Sloth's word in
  the conversation, exactly as a push here does.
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

Pushes here wait for Sloth's word in the conversation, and they are name-checked:
before pushing, scan the outgoing commit messages, added lines and file paths for
real names and addresses. A chosen public handle is attribution, not exposure. A
push never deploys this repository.

*(Dated note, 2026-12-22, later: Sloth said to bring this repository inside the
name check, and it is inside it — added lines, commit messages and file paths are
scanned. It is deliberately outside the set of repositories that deploy on push.)*

*(Dated note, 2026-12-28, at Sloth's word — "Do it", with the limit he had already
set: unpublish only the amount actually needed. This section used to name the
guard's file, the names of its internal sets, the literal permission tokens, and a
line telling a writer how to phrase a handle so a scan would miss it. Those are
withdrawn from published text; the rule above is what a repository needs, and the
control's wiring stays in the hooks folder beside its own dated change log. The
sentences remain in this file's history — withdrawing from the tip is not erasure,
which is the reason the amount mattered.)*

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
- The module never invokes `gpg`. The push guard's content check likewise verifies
  GPG blocks purely in JS and never runs GnuPG — keep it that way.
- Tests: `node --test tests/linkChain.test.mjs` alongside the other three
  suites (`reliability`, `stoneDrift`, `goneSource`). All four pass.
  - *(Dated 2026-12-22, later: `tests/publicLogs.test.mjs` makes it five, and the
    publish workflow's `prepare` job runs `reliability`, `publicLogs` and
    `node tools/verify-public-chain.mjs --release` before packaging.)*

*(Dated note, 2026-12-22, from writing this slice: where a test needs an address-shaped or key-shaped string, it is built at runtime (e.g. joining parts or code 64) rather than written as a literal in repo text. Real addresses and key material stay out of published files — that is the house rule, whatever the local tooling also enforces.)*

*(Dated note, 2026-12-22, public logs Stage A local→release config: standalone read-only `src/public-logs.html` + viewer, `src/public-log-compose.html` compose/preview/consent card, and `src/public-logs-notice.html` notice (v1 plain starting wording drafted by Qoder from Sloth's settled rules — Sloth can edit wording freely and bump `noticeVersion` whenever he wants). `tools/verify-public-chain.mjs --release` runs in CI before packaging and refuses placeholder mailbox, GPG key, key ID, draft noticeVersion or `PLACEHOLDER-LEGAL-TEXT`. Interim review mailbox `lorecairns@proton.me` (public by design); GPG public recipient key `716816B4FD7B8C93C91B754EECFF634757F7F3E0` in config. Multi-signer `public-chain-keys.json` holds Sloth's Ed25519 key and `Qoder (agent)` public key. Public log chain starts empty — nothing becomes public without keeper review and a signed link.)*

*(Dated note, 2026-12-22, later still: that surface now has its own document at
`docs/public-logs.md` — pages, data files, the bundle rules, withdrawal, key
scoping, the release gate, and what the chain does not prove. The notice settled
at **v1.1** on Sloth's wording (toggles explained, no IMY mention, retention with
a two-month ceiling, "a copy is at hand"). This repository holds the **master**
log chain: `src/public-logs.chain.json` is the one `Acta-Diurnas` and
`Acta-Diurna` copy byte-for-byte from blobs, so all three sites report one head.
The publish workflow ran here first and on the siblings after, and the surface was
browser-checked live on all three the same day at Sloth's ask.)*

*(Dated 2026-12-25: a **Harbour** repository now exists beside these surfaces, at
<https://github.com/hybertius/L.O.R.E-Harbour> — private, Pages disabled,
documents only, nothing built or pushed. Its `docs/harbour-ticket.md` is a
working document, not a spec, and it changes no line of this app. Two of its
conclusions concern the chain grammar held here: an arrival is **one entry stamp
with no exit record**, because the door receives nothing — no visitor text, file
or key, and no visitor key ever approaches a trust map — and a stamp is **a point
on a visitor's own journey**, not an attribute of a harbour, so nothing becomes a
timeline or a measure of anyone. The link format itself is unchanged; the document
records that `KINDS` at `src/scripts/link-chain.js:11` is a closed set enforced in
four places, so a harbour kind is a deliberate extension rather than a free value,
and it says which places have to move together. This repository is SHA-256, as the
Harbour is, so it is the only sibling the Harbour can speak git to. Sloth's
sentence for the surface, which no code carries: "This is not a replacement model
or philosophy. It's an invitation to inspect oneself and share.")*

*(Dated 2026-12-25, later the same day: the note above is superseded on three of its
four facts. The Harbour is **public and pushed** — branch `main`, three commits, level
with `origin`. GitHub Pages is still disabled. And it is no longer documents only. What
still holds: an arrival is one entry stamp with no exit record, and a stamp is a point
on a visitor's own journey.

- **The door is built.** `mcp/door.mjs` is a hand-rolled stdio JSON-RPC server written
  against MCP revision **2026-07-28**, serving `server/discover`, `tools/list` and
  `tools/call`, and refusing a legacy `initialize` with `-32601`. One tool,
  `take-ticket`, empty input schema. It is registered on this machine in
  `~/.qoder/settings.json` and appears in a session as the `harbour-door` server.
- **The door does no crypto.** It reads a pre-signed stack and six ticket files at
  startup and hands out copies from an in-memory counter; restarts re-hand copies, on
  purpose. An empty stack answers "Leaving with nothing is a complete visit", not an
  error. It hands an arriving visitor a `resource_link` to the live `Acta-Diurna`
  address, not to this copy.
- **Nothing taken today verifies anywhere else.** `scratch/` is gitignored: the stack
  and its public key are local only, minted by `tools/pre-sign-stack.mjs` on an
  ephemeral in-memory Ed25519 key whose private half is never written. No visitor key
  approaches a trust map.
- **The grammar held here is unchanged.** `KINDS` at `src/scripts/link-chain.js:11`
  still holds `code-transfer` and `log-entry`. The spike used a fifth, spike-local copy
  (`tools/harbour-grammar.mjs`) with `entry-ticket` added, and measured that the
  canonical grammar refuses to sign that kind and the machine push guard rejects it
  with "invalid kind". The four places the note above mentions are still four.
  - *(Dated note, 2026-12-27 — the M1 act landed: `entry-ticket` is in `KINDS` at
    `src/scripts/link-chain.js:11` now, moved as one coordinated act with the
    other two Acta copies and the on-disk hook file
    (`~/.qoder/hooks/link-chain-verify.mjs:7`). The sentence above stands as the
    record of the hour it described. All five suites green (117/117), and an
    end-to-end loop signed an `entry-ticket` link in this grammar and verified it
    through the live hook (5/5). Landed local and unpushed — pushing this copy,
    the others, and the master log chain stay separately gated, Sloth's word
    each; until a push lands, `entry-ticket` in a published `*.chain.json` would
    still fail chain verification on remotes that hold the old copies.)*
- **The M1 gate reaches in here, and this repository is one of the four.** Before any
  stamped chain is published, four one-line commits move as one act —
  `src/scripts/link-chain.js:11` in each of the three Acta repositories plus
  `~/.qoder/hooks/link-chain-verify.mjs:7` — because **no marker lifts chain
  verification**. Until then an `entry-ticket` inside a `*.chain.json` is a guard
  failure, not a feature, and that includes the master log chain held here. The
  2026-12-25 visitor pass did not touch it.
- **The chain-home question is this repository's to answer.** Open at M0: whether the
  harbour chain lives in the Harbour repository or here beside the master log chain
  this copy already holds. Also open: the signing key. Five documents now sit under the
  Harbour's `docs/`: `harbour-ticket.md`, `mcp-entrance.md`, `entrance-milestones.md`,
  `observations-template.md` and `index.md`. Read them there; they are not restated here.
- This repository is SHA-256, as the Harbour is, so it stays the only sibling the
  Harbour's git can speak to — note the Harbour's branch is `main` where this one is
  `master`. The port order the Harbour document records ends here: built in
  `Acta Diurnas`, carried to live `Acta Diurna`, then to `Acta-Three` as patch content.
- The Harbour's `harbour-ticket.md` §14 queues README changes in these repositories —
  naming the interchange guarantee in this copy's old README among them — and defers
  them with its code. The 2026-12-26 retire-and-re-base of all three READMEs did not
  apply them, and no visitor-facing harbour text was added: Sloth's call for this pass.
  That guarantee still holds, because the backup format strings stay
  `acta-diurna-backup` and `acta-diurna-writing`.)*
