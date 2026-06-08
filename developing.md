# Midnight — Developer Toolchain & Transaction Flow

Confidence: **(team)** / **(likely)**. Version pins drift — re-check `docs.midnight.network/relnotes` + the `dev-updates` Discord channel.

## Org / package gotcha

Repos live under **`github.com/midnightntwrk`** (no hyphen) — `midnight-ntwrk` is empty/alias. All **npm packages** are scoped **`@midnight-ntwrk/*`** (hyphenated). ~57 repos, Apache-2.0. (team)

## SDKs (`@midnight-ntwrk/*`)

**Midnight.js** — main TS dApp framework (web3.js/polkadot.js analog). Barrel `@midnight-ntwrk/midnight-js` + ~14 sub-packages (all 4.1.1, Jun 2026):
- `midnight-js-contracts` (deployContract / circuit calls)
- `midnight-js-indexer-public-data-provider` (GraphQL public data)
- `midnight-js-http-client-proof-provider` (proof server client)
- `midnight-js-level-private-state-provider` (encrypted LevelDB / browser / Node storage)
- `midnight-js-node-zk-config-provider` / `-fetch-zk-config-provider` (proving/verifying keys + ZK IR)
- `midnight-js-network-id`, `-compact`, `-types`, `-utils`, `-protocol`, `-logger-provider`

**Wallet SDK** (`midnightntwrk/midnight-wallet`, TS) — split per token type (June 2026):
- `wallet-sdk` 1.1.0 (barrel; preferred consumer entry)
- `wallet-sdk-facade` 4.0.1 (`WalletFacade` unifies shielded+unshielded+dust)
- **`wallet-sdk-unshielded-wallet` 3.1.0** (transparent NIGHT, **no ZK**). ⚠️ Docs still cite 2.1.0 — **pin explicitly.**
- `wallet-sdk-shielded` 3.0.1 (ZK / Zswap), `wallet-sdk-dust-wallet` 4.1.0 (DUST fees)
- `wallet-sdk-capabilities` 3.3.1 (tx balancing), `-indexer-client` 1.2.2, `-address-format` 3.1.2 (Bech32m), `-abstractions` 2.1.0 (`NetworkId` enum), `-hd` (BIP32/39/44 + CIP-1852), `-node-client`, `-prover-client`
- Ledger primitives via `@midnight-ntwrk/ledger-v8` 8.1.0. Packages use Effect.ts + rxjs (state via Observable `.subscribe`). ⚠️ Version skew across packages is real (shielded README still imports ledger-v7).

**Other core repos:** `midnight-node` (Rust/Substrate validator + toolkit CLI), `midnight-indexer` (Rust GraphQL, Postgres+NATS), `midnight-ledger` (Rust+WASM tx structure + Impact VM; npm `ledger-wasm`/`onchain-runtime-wasm`/`zkir-wasm`), `midnight-zk` (PLONK/KZG from Halo2; crates `midnight-proofs`/`-curves`/`-circuits`), `midnight-local-dev` (one-command Docker: node :9944, indexer :8088, proof server :6300), `midnight-dapp-connector-api` (CIP-30-style window-injected wallet API, npm 4.0.1). Scaffolds: `example-counter`, `example-bboard`, `example-hello-world`, `midnight-awesome-dapps`.

## Compact (smart-contract language)

Statically-typed, TS-adjacent DSL for provable contracts with private state. Compiles to **TS bindings + ZK IR (ZKIR)**.

- **Install (Rust-based native installer, NOT npm):**
  `curl --proto '=https' --tlsv1.2 -LsSf https://github.com/midnightntwrk/compact/releases/latest/download/compact-installer.sh | sh` then `source ~/.zshrc`
- Toolchain: `compact update` / `compact update 0.28.0` (pin). Verify `compact --version`, `compact compile --version`.
- **Compiler versioned separately from language:** compiler **0.31.0** ships lang **0.23.0**. Check with `compactc --language-version`.
- Building blocks: `pragma language_version`; `export circuit` (bounded — no recursion, finite loops, compile-time-fixed sizes; `pure`); `witness` (private-state callbacks from TS); `export ledger` (public state); `constructor`; `module`/`import`/`export`. Types: Boolean, Field, Uint<n>, Bytes<n>, Vector<n,T>, tuple, struct, enum. Ledger state: Counter, Map, Set, List, Merkle tree — all fixed-size. Output: `.d.ts`, `.js`, `zkir`, JSON metadata.
- **Limitations (team):** no dynamic indexing of witness/ledger vectors (`vec[value]` = parse error); `Map` cannot be a `witness` type. Shielded coin location unknown at tx-creation — use stdlib `spend_immediate`/`merge_immediate` for same-tx receive+spend.
- Source: **`LFDT-Minokawa/compact`** (Linux Foundation); `midnightntwrk/compact` = distribution. Runtime `compact-runtime` 0.16.0, `compact-js` 2.5.1. OpenZeppelin Compact libs are alpha/unaudited.

## Proof server

Local **Docker** ZK-proof service on **port 6300**:
`docker run -p 6300:6300 midnightntwrk/proof-server:8.0.3 midnight-proof-server -v`
Inputs processed locally; data never leaves the machine. SDK: `provingServerUrl: new URL('http://localhost:6300')`.
⚠️ **Unshielded transactions do NOT use the proof server** (no ZK) — only shielded tokens + contract circuits do. ⚠️ Remote proof servers via Lace are unavailable — use local Docker. (team, 2026-03-28)

## Indexer-WS sync requirement (load-bearing)

Wallets **cannot build transactions until synced.** `start()` opens node+indexer connections and scans; `waitForSyncedState()` blocks until initial scan completes. State is an rxjs Observable: `w.state.subscribe(s => { s.progress; s.balances })`. The long-lived WS sync is **exactly why a server-side integration runs a sidecar** with an LRU of warm synced wallets. `wallet.serialize()` + `WalletBuilder.restore()` resume warm and skip cold sync.

Reality checks (team/likely): testnet submit latency ~1 min; ⚠️ indexer **visibility lag ~13 min** (indexer sees tx well after submission — tune timeouts accordingly); node↔indexer desync → "indexer cannot reach node" errors.

## Transaction flow — unshielded (NIGHT) build → sign → submit

**`UnshieldedWallet` lifecycle** (transparent tokens, no ZK):
1. `config` — `{ networkId, indexerClientConnection: { indexerWsUrl, indexerHttpUrl }, txHistoryStorage }`
2. `createKeystore(randomBytes(32), networkId)` (32-byte seed)
3. `UnshieldedWallet(config).startWithPublicKey(PublicKey.fromKeyStore(keystore))`
4. `await w.start()` → indexer sync
5. `await w.waitForSyncedState()` → block until synced
6. `w.transferTransaction([{ type, receiverAddress, amount: 1000n }], ttl)` → build
7. balance via `balanceUnprovenTransaction` / `balanceUnboundTransaction`
8. **Sign PER SEGMENT:** `signUnprovenTransaction(tx, signSegment)` — Midnight signs each segment, not the whole tx once
9. Submit → serialized signed **extrinsic** to the **Substrate node over relay WS** (`wss://rpc.<env>.midnight.network`), NOT the indexer

**Segment-signing internals (team-confirmed, SDK source):**
- A `SegmentToSign` carries **`index`** (ordinal), **`role`** (HD role), **`dataHex`** (0x-prefixed message).
- **Roles (complete): `NightExternal`** (unshielded) + **`Zswap`** (shielded). Rule: intent with a guaranteed/fallible unshielded offer → `NightExternal`; else `Zswap`. Plus HD role index 4 = ECDSA for NIGHT.
- **Signature scheme: BIP-340 (Schnorr).** Payload = canonical **`intent.signatureData(segmentId): Uint8Array`**, hex 0x-prefixed. SDK iterates `tx.intents` (`Map<number, Intent>`), signs each.
- **NIGHT transfer outputs go in `fallibleUnshieldedOffer`** (executes only if guaranteed segments succeed). Each input shares the intent-level payload `signatureData(1)`, signed N times into distinct segment indexes.
- **DUST registration lives in intent #1, segment 1 (guaranteed), signed NightExternal** (`signatureData(1)`).
- **Guaranteed vs fallible** = cost-model boundaries (must-succeed vs may-fail, separate cost limits). Ledger-v8 8.0.2→8.0.3 tightened these.
- **Submission gotcha (Path C relevant):** SCALE-encode the unproven tx, then **wrap in a Substrate extrinsic calling `midnight.sendMnTransaction(Vec<u8>)`** — NOT `author_submitExtrinsic` on raw tx bytes.
- ⚠️ Segment-ID collisions ("key (segment_id) collision during intents merge") happen with witness-heavy contracts.

**Facade pipeline:** `transferTransaction → signRecipe (unshielded only) → finalizeRecipe (proving via proof server) → submitTransaction (→ substrate node via relayURL)`.

## Dev gotchas (team/likely, from Discord)

- **Node.js v20 breaks example scaffolds** — downgrade to **v18.18.1** (`sudo n 18.18.1`).
- **`COMPACT_HOME` confusion** → "failed to locate file `std.compact`" / "line 1, char 1" parse errors; point it at the install dir. Team prefers running compactc via Docker.
- **Compiler↔examples-zip version mismatch** is a recurring break — match them.
- `WalletBuilder.buildFromSeed` wants a **32-byte hex seed, NOT a mnemonic** ("expects 32 byte string"). `wallet-sdk-hd` has no BIP39 mnemonic→seed — bring your own.
- **`dapp-connector-api` can't read shielded balances** (tDUST is shielded) and exposes **no transfer-tx API** — to transfer you must author a Compact circuit; proving via `walletApi.balanceAndProveTransaction(tx, [])`.
- **Lace** = supported wallet (Chrome ext); **1AM** = lighter CLI alternative (works where Lace hangs at "Balancing transaction"). No hardware-wallet support yet.
- Oversized prover files → tx too big for a block → submission fails.
- ⚠️ **Supply-chain (2026-03-31):** malicious `plain-crypto-js@4.2.1` affected axios 1.14.1/0.30.4; several Midnight repos pin axios with `^` ranges — audit/lock axios.
