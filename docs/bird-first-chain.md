# Bird's first chain — two links signed on Bird's machine

Date recorded: 2026-12-23

`docs/bird-first-chain.chain.json` is a two-link `acta-chain-link/1` chain signed entirely on Bird's
machine. Both private keys stayed on her machine under `%USERPROFILE%\Keys-Acting\`; no private key
material was involved in creating, transporting, or checking this record.

Copies of the signed links are recorded here publicly. Bird's originals remain on her own machine.
Like every `.chain.json` file in this repository, this file is **append-only**: new links may only be
added after the last one (with `prevSha256` equal to the previous link's `linkDigest` and a valid
signature from a key listed in `../src/public-chain-keys.json`). The push guard enforces signature,
trusted-key, chain-linkage, and append-only checks on push.

## The two links

1. **`Bird`** (`ref`: `bird-first-link`)
   - Signed text: `"Bird was here — first signed link from Bird's machine."`
   - `contentSha256`: `b977ee7454b9d3bedb12b0b1efb200933c7d5b42ebf80fbfa446c2e8f0e9ef66`
   - `prevSha256` (genesis): `0000000000000000000000000000000000000000000000000000000000000000`
   - `linkDigest`: `136cc6b7e6acbae9b5cb4e6b21aaca8a4f6da494d65d83a0977654e4d5e3af63`

2. **`Qoder (In Birds Domain)`** (`ref`: `qoder-in-birds-domain-first`)
   - Signed text: `"Qoder (In Birds Domain) countersigned from Bird's machine."`
   - `contentSha256`: `337cd7b5dedba3c355e75d811005a21f76dd4313334d0776b346adc141f0dd64`
   - `prevSha256` (link 1's `linkDigest`): `136cc6b7e6acbae9b5cb4e6b21aaca8a4f6da494d65d83a0977654e4d5e3af63`
   - `linkDigest` (chain head): `e1b685e974287f9a28a5390a08e4a40434d0d540f2349aeaa40468c0437c38e4`

## Check it yourself — no clone, no install, Node 18+

Save the block below as `check-bird-chain.mjs`. It reads only public files and checks content hashes,
trusted-key membership, Ed25519 signatures, and `prevSha256` linkage.

- **Without cloning**: open [bird-first-chain.chain.json](./bird-first-chain.chain.json) on GitHub,
  click **Raw**, copy the browser URL up to and including `docs/` (so it ends in `.../docs/` or
  `.../docs/?...` stripped), and run:
  `node check-bird-chain.mjs "<paste-that-folder-url-here>"`
- **From a clone of this repository**, run from the repository root:
  `node check-bird-chain.mjs --local`

```js
import { createHash, createPublicKey, verify } from "node:crypto";
import { readFile } from "node:fs/promises";

const arg = process.argv[2];
if (!arg) {
  console.log('Usage: node check-bird-chain.mjs --local   OR   node check-bird-chain.mjs "<raw folder URL ending in /docs/>"');
  process.exit(1);
}
const readJson = async (fileName) => {
  if (arg === "--local") return JSON.parse(await readFile(fileName, "utf8"));
  const url = fileName.startsWith("docs/") ? arg.replace(/\/$/, "") + "/" + fileName.slice(5) : new URL("../" + fileName, arg.replace(/\/$/, "") + "/").href;
  const r = await fetch(url);
  if (!r.ok) throw new Error(`HTTP ${r.status} fetching ${url}`);
  return r.json();
};

const chain = await readJson("docs/bird-first-chain.chain.json");
const keys = await readJson("src/public-chain-keys.json");
const texts = [
  "Bird was here — first signed link from Bird's machine.",
  "Qoder (In Birds Domain) countersigned from Bird's machine.",
];

const b64 = (s) => Buffer.from(s.replace(/-----[^-]+-----/g, "").replace(/\s+/g, ""), "base64");
const sha = (b) => createHash("sha256").update(b).digest("hex");

let prev = "0".repeat(64);
for (let i = 0; i < chain.length; i++) {
  const l = chain[i];
  const coreObj = {
    schema: l.schema, kind: l.kind, contentSha256: l.contentSha256,
    prevSha256: l.prevSha256, from: l.from, ref: l.ref, pubKey: l.pubKey,
  };
  const core = JSON.stringify(coreObj);
  const trusted = keys[l.from] !== undefined && b64(keys[l.from]).equals(b64(l.pubKey));
  const sigOk = verify(null, Buffer.from(core, "utf8"), createPublicKey({ key: b64(l.pubKey), format: "der", type: "spki" }), b64(l.signature));
  const contentOk = i < texts.length ? l.contentSha256 === sha(Buffer.from(texts[i], "utf8")) : "check text yourself";
  const linkOk = l.prevSha256 === prev;
  prev = sha(Buffer.from(JSON.stringify({ ...coreObj, signature: l.signature }), "utf8"));
  console.log(`${i} ${l.from}: trustedKey=${trusted} sigOk=${sigOk} linkOk=${linkOk} contentOk=${contentOk} digest=${prev}`);
}
```

Or with this repository cloned, using the reference verifier (`verifyLink` returns `signer` from the
trusted map, not from `from` text):

```bash
node --input-type=module -e "import { verifyChain } from './src/scripts/link-chain.js'; import fs from 'node:fs'; console.log(await verifyChain(JSON.parse(fs.readFileSync('docs/bird-first-chain.chain.json','utf8')), JSON.parse(fs.readFileSync('src/public-chain-keys.json','utf8'))));"
```

Expected: `ok: true`, `count: 2`, `signers: ["Bird","Qoder (In Birds Domain)"]`,
`head: "e1b685e974287f9a28a5390a08e4a40434d0d540f2349aeaa40468c0437c38e4"`.
