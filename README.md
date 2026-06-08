# midnight-skill

A portable **agent skill** (Claude Code / Agent SDK format) that gives an AI coding agent accurate, verified knowledge of **[Midnight Network](https://midnight.network)** — its ZK/privacy model, NIGHT/DUST tokenomics, the `@midnight-ntwrk/*` SDKs, Compact contracts, and the unshielded (NIGHT) transaction build → sign → submit flow.

Built because agents reliably get Midnight specifics wrong (consensus, the NIGHT vs DUST distinction, BIP-340 segment signing, `midnight.sendMnTransaction` submission). Facts here are verified against the official docs, the [`midnightntwrk`](https://github.com/midnightntwrk) GitHub org, SDK source, and team confirmations from the Midnight Discord.

## Files

| File | Contents |
|------|----------|
| `SKILL.md` | Entry point + frontmatter + quick-reference (NIGHT/DUST, signing, networks) |
| `concepts.md` | The chain, tokens, networks, distribution |
| `developing.md` | SDKs, Compact, proof server, tx flow, dev gotchas |

## Use

**Claude Code / Agent SDK:** drop this folder into your skills directory:

```bash
git clone https://github.com/Gero-Labs/midnight-skill ~/.claude/skills/midnight
```

The agent loads `SKILL.md` and pulls `concepts.md` / `developing.md` by task. Any other agent runtime can read the Markdown directly.

## Freshness

Facts are tagged team-confirmed > likely > speculative. Midnight is moving fast (mid-2026: Kūkolu federated phase) — re-check [`docs.midnight.network/relnotes`](https://docs.midnight.network) and the Discord `dev-updates` channel before pinning a version.

## License

MIT — see [LICENSE](LICENSE).

Maintained by [A.D. Labs / Gero Wallet](https://gerowallet.io).
