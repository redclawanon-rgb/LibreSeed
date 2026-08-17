<div align="center">

# LibreSeed

**Decentralized, censorship-resistant distribution and discovery for open-weight AI models.**

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](./LICENSE)
[![Status: Pre-Alpha](https://img.shields.io/badge/status-pre--alpha-orange.svg)](#roadmap)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](./CONTRIBUTING.md)

</div>

---

LibreSeed makes open-weight models **permanently available and easily discoverable** without
relying on any single company or platform. Model weights are content-addressed,
cryptographically verified, and seedable by anyone. Discovery happens over Nostr. Persistence
is provided by IPFS + Filecoin. Local-first by design.

---

> ### ⚠️ Scope correction — 2026-08-17
>
> This repo's first draft claimed a signed manifest format and a Nostr discovery layer were
> missing and therefore ours to build. **We then read the code of the two projects we credit.
> Both already exist**: [Atlas ships a v1.0 signed manifest spec](https://github.com/noemaai-labs/noema-atlas/blob/main/docs/manifest-spec.md)
> plus a registry, and Mesh LLM ships a full Nostr subsystem including model-pack discovery.
>
> The remaining gap is narrower and, we think, better: **durability** (nobody archives),
> **cross-format interop** (Atlas manifests and Mesh model packs are mutually invisible), and
> **redundancy as a visible fact**. See [`PROJECT.md`](./PROJECT.md) and the scope issue.
> Sections below still describing a LibreSeed-native manifest or discovery layer are superseded
> and being rewritten.

## The problem, and what we do about it

Open-weight models are only "open" for as long as somebody keeps hosting them. Today that
somebody is almost always a single hub, and a model's continued existence depends on that
hub's terms of service, its legal exposure, its funding, and its willingness to keep serving a
file. A weight file that vanishes is not open — it is merely *formerly* available. **LibreSeed
decouples a model's identity from its host:** every model is addressed by the hash of its
contents rather than by a URL, announced through a relay network nobody owns, and stored
redundantly by anyone who chooses to seed it. If a hub delists a model tomorrow, the manifest
still resolves, the bytes still verify, and any seeder in the world can serve them.

## Why this exists

This is not hypothetical. Models get pulled from centralized hubs for a wide range of reasons —
license disputes, DMCA claims, regional regulation, safety policy changes, corporate strategy
shifts, or simply an org deleting its account. Some of those removals are entirely reasonable.
**The problem is not that removals happen; it is that a single removal is globally effective.**

When one platform is the only practical distribution path:

- **Reproducibility breaks.** A paper citing a model becomes unverifiable once the weights are gone.
- **Archival is accidental.** Preservation depends on whoever happened to keep a local copy, with no way to prove it is the same file.
- **Verification is trust-based.** Mirrors appear on random file hosts with no way to confirm the bytes are unmodified.
- **Jurisdiction becomes global.** One country's rules silently determine what everyone can download.
- **Long-tail models die first.** Small, specialized, and non-English models are the least commercially defensible and the first to disappear.

LibreSeed's position is narrow and deliberate: **we take no view on which models deserve to
exist.** We make availability independent of any single operator's decision, and we make
integrity independent of trust. What people choose to publish, seed, or run is theirs to decide.

## Credit where it's due

LibreSeed is **not** an attempt to rebuild what already works. Two independent projects have
already solved large parts of this problem, and our explicit strategy is to interoperate with
them rather than compete:

### [Noema Atlas](https://atlas.noemaai.com/) — verified weight distribution

Atlas already does the hard part of *getting bytes to disk safely*: it pulls GGUF, Safetensors,
and MLX weights across Hugging Face, HTTPS mirrors, **iroh** peers, and BitTorrent swarms,
verifies the complete file before it enters the library, quarantines content that doesn't match,
and keeps identical bytes once via content-addressed storage. It hands finished models to
LM Studio and Ollama without a second download.

**What LibreSeed adds:** a discovery and persistence layer *above* that transport. Atlas answers
"fetch this model safely." LibreSeed answers "which models exist, who is seeding them, and how do
they stay alive when nobody is looking?"

### [Mesh LLM](https://github.com/Mesh-LLM/mesh-llm) — decentralized inference

Mesh LLM turns a mix of GPU and CPU machines into one shared inference cluster, built in Rust on
**iroh** and llama.cpp. It pre-splits models into layers so each node downloads only what it
needs, allocates layers to pipeline stages over the lowest-latency paths, and exposes an
OpenAI-compatible API.

**What LibreSeed adds:** a supply line. Mesh LLM needs layers on nodes; LibreSeed knows where every
layer lives, verified. The **Inference Bridge** (Phase 3) resolves a LibreSeed manifest into the
per-layer fetch plan a mesh node actually wants.

### The convergence worth noticing

**Atlas and Mesh LLM already share a transport: [iroh](https://iroh.computer/).** That is not a
coincidence we are exploiting so much as a signal that the ecosystem is converging on a common
P2P substrate. LibreSeed is designed to sit on top of that convergence rather than beside it.

> **On affiliation:** Noema Atlas and Mesh LLM are independent projects. They have not endorsed
> LibreSeed and are not affiliated with it. The integration work described here is ours to do,
> against their public interfaces, and we will approach both communities before assuming
> anything about their roadmaps. Nothing in this document should be read as a commitment made on
> their behalf.

## Architecture

Five layers, each replaceable, none owned by anyone:

```
┌──────────────────────────────────────────────────────────────────┐
│  INFERENCE BRIDGE   manifest ──▶ per-layer fetch plan            │
│                     Mesh LLM · llama.cpp · Ollama · LM Studio    │
├──────────────────────────────────────────────────────────────────┤
│  CATALOG            static, reproducible index built from relays │
│                     any mirror; no server required to browse     │
├──────────────────────────────────────────────────────────────────┤
│  CLIENT             libreseed CLI — resolve, verify, seed, pin   │
│                     local-first; works offline against cache     │
├──────────────────────────────────────────────────────────────────┤
│  DISCOVERY          Nostr events: model manifests, seeder        │
│                     announcements, revocations, attestations     │
├──────────────────────────────────────────────────────────────────┤
│  STORAGE            IPFS (CIDs) + Filecoin (durability deals)    │
│                     BitTorrent / iroh for hot-path bandwidth     │
└──────────────────────────────────────────────────────────────────┘
```

| Layer | Responsibility | Built on |
| --- | --- | --- |
| **Storage** | Content-addressed bytes and long-term durability | IPFS, Filecoin, BitTorrent, iroh |
| **Discovery** | Announce and find models without a central index | Nostr relays, signed events |
| **Client** | Resolve a name → manifest → verified bytes on disk | Rust/Go CLI (TBD, see [#4](../../issues/4)) |
| **Catalog** | Human-browsable, reproducible, statically hostable index | Generated from relay events |
| **Inference Bridge** | Hand verified weights to a runtime | Mesh LLM, llama.cpp, Ollama, LM Studio |

**Design commitments:**

- **Content addressing is the identity.** A model *is* its hash. Names are conveniences that point at hashes; they are never authoritative.
- **Verification is not optional and not deferred.** Bytes are checked before they are usable, never after.
- **No required server.** Every layer degrades to something a single person can run — or to a local cache with no network at all.
- **Signatures ≠ endorsement.** A signed manifest proves *who published it*, not that anyone vouches for the contents.
- **Boring formats.** Manifests are readable, diffable, and archivable without our tooling. If LibreSeed disappears, the data outlives it.

See [`docs/ARCHITECTURE.md`](./docs/ARCHITECTURE.md) for the full rationale, including what we
are explicitly *not* building.

## Quick start

> **Pre-alpha.** The CLI does not exist yet — [issue #4](../../issues/4) is the skeleton, and it is
> a great first contribution. The commands below are the target interface, published early so the
> design can be argued with before it is written.

```bash
# Install (not yet published)
cargo install libreseed        # planned
# or: brew install libreseed   # planned

# Find a model — queries Nostr relays, no account or API key
libreseed search "qwen3 coder gguf"

# Inspect before downloading: publisher, size, CID, seeders, signatures
libreseed info libreseed:bafybei...

# Fetch with verification (fails closed on hash mismatch)
libreseed get libreseed:bafybei... --out ./models

# Keep it alive for everyone else
libreseed seed ./models/qwen3-coder-q4.gguf

# Publish a model you host
libreseed publish ./my-model.gguf \
  --name "my-org/my-model" \
  --license apache-2.0 \
  --relay wss://relay.example.com

# Request a Filecoin deal for long-term durability
libreseed pin bafybei... --duration 540d
```

**Contributing does not require any of this to exist.** The Nostr event schema
([#1](../../issues/1)) and the catalog generator ([#3](../../issues/3)) can be built and tested
independently of the client.

## Roadmap

### Phase 1 — Core distribution + Nostr discovery
- [ ] Model manifest format (content-addressed, signed, versioned)
- [ ] Nostr event schema for manifests and seeder announcements ([#1](../../issues/1))
- [ ] CLI skeleton: `search`, `info`, `get`, `verify` ([#4](../../issues/4))
- [ ] IPFS add/fetch with fail-closed verification
- [ ] Reference relay set + a documented "run your own" path

### Phase 2 — Filecoin pinning + catalog
- [ ] Filecoin pinning helper and deal-status tracking ([#2](../../issues/2))
- [ ] Static catalog generator — reproducible, statically hostable ([#3](../../issues/3))
- [ ] Publisher identity, key rotation, and revocation events
- [ ] Redundancy metrics: how many independent seeders does a model actually have?

### Phase 3 — Mesh LLM bridge + seeder tooling
- [ ] Inference Bridge: manifest → per-layer fetch plan for Mesh LLM
- [ ] Layer-level content addressing (fetch only the layers a node needs)
- [ ] Seeder daemon: bandwidth caps, scheduling, storage budgets
- [ ] Ollama / LM Studio handoff parity with Atlas
- [ ] Archival mode: mirror an entire tag or publisher

**Not on the roadmap, on purpose:** a token, a chain, a hosted service, a moderation system, or a
competing model hub. See [`docs/ARCHITECTURE.md`](./docs/ARCHITECTURE.md#what-we-are-not-building).

## Contributing

This project is at the stage where **architecture arguments are worth more than code.** If you
think a layer is wrong, open an issue and say why — that is a contribution, and right now it is
the highest-value one.

Labelled starting points:

| Issue | Good for |
| --- | --- |
| [Nostr event schema for model manifests](../../issues/1) | Nostr/protocol people; no Rust needed |
| [Filecoin pinning helper](../../issues/2) | Filecoin/web3 storage experience |
| [Static catalog generator](../../issues/3) | Frontend/SSG; fully independent of the CLI |
| [CLI skeleton](../../issues/4) | Rust or Go; sets the shape of everything else |
| [Documentation improvements](../../issues/5) | Anyone — genuinely, including "this paragraph is confusing" |

Read [`CONTRIBUTING.md`](./CONTRIBUTING.md) first. Be aware of
[`CODE_OF_CONDUCT.md`](./CODE_OF_CONDUCT.md). For anything security-sensitive, follow
[`SECURITY.md`](./SECURITY.md) rather than opening a public issue.

## License

[Apache-2.0](./LICENSE). Chosen over MIT for its explicit patent grant, which matters in a field
this heavily patented, and for compatibility with the surrounding ecosystem.

---

<div align="center">
<sub><b>A model that only one company can host is not open.</b></sub>
</div>
