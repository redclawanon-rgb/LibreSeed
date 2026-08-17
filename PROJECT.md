# PROJECT.md — what LibreSeed is, in one page

**LibreSeed is connective tissue, not a rewrite.**

Every major capability this project needs already exists in a mature, maintained, better-funded
project. Our central design decision — the one everything else follows from — is to **combine the
strongest existing components rather than reinvent them.**

## The components we are standing on

| We need | We use | Not building our own |
| --- | --- | --- |
| Content-addressed bytes | **IPFS** | addressing scheme |
| Long-term durability | **Filecoin** | storage market |
| Swarm bandwidth | **BitTorrent**, **[iroh](https://iroh.computer/)** | transport |
| Verified multi-source fetch | **[Noema Atlas](https://atlas.noemaai.com/)** | downloader |
| Decentralized inference | **[Mesh LLM](https://github.com/Mesh-LLM/mesh-llm)** | inference engine |
| Identity + discovery | **Nostr** | account system, index |
| Local runtimes | **llama.cpp**, **Ollama**, **LM Studio** | runtime |

## CORRECTION (2026-08-17): our "what's missing" list was wrong

The first version of this document claimed a manifest format and a discovery layer were
missing and therefore ours to build. **We checked the code. Both already exist**, in the two
projects we credit:

| We claimed was missing | Actually already shipped |
| --- | --- |
| A signed manifest format | **Atlas [`docs/manifest-spec.md`](https://github.com/noemaai-labs/noema-atlas/blob/main/docs/manifest-spec.md) v1.0** — canonical JSON, Ed25519, self-verifying (publisher key embedded pre-canonicalization), with publisher identity, model metadata, license + a `redistribution` field, and the permitted fetch sources. Plus `crates/registry` for publishing and resolving them. |
| A Nostr discovery layer | **Mesh LLM `crates/mesh-llm-host-runtime/src/network/nostr/`** — `discovery.rs`, `publish.rs`, `keys.rs`, `contracts.rs`, and `model_packs.rs`, with an integration test at `crates/mesh-client/tests/nostr_discovery.rs`. Nostr discovery of model packs is not a plan there; it is shipped code. |

Leaving those claims up would have been the exact failure this document warns against — and
worse, it would have implied we credited two projects without reading their code. Correcting it
in place, visibly, rather than quietly editing history.

## What is *actually* missing, after that correction

The honest remaining gap is narrower than we first wrote, and we think it is more defensible:

1. **Durability.** Atlas distributes; Mesh serves; **nobody archives.** There is no layer today
   that turns "several people currently have this" into "this will still resolve in five years."
   Filecoin deals, deal renewal, and redundancy accounting are genuinely unowned.
2. **Cross-project interop.** Atlas manifests and Mesh model packs are two good formats that do
   not know about each other. A model published for Atlas is not discoverable by a Mesh node, and
   vice versa. Nothing bridges them.
3. **Redundancy as a visible fact.** "How many *independent* seeders does this model have, and is
   any of it durable?" is unanswerable today. A model with one seeder and no deal should not look
   identical to a well-replicated one.

**This narrower scope is proposed, not settled** — see the scope issue on the tracker. If a
reader thinks even this is already solved somewhere, that is the single most valuable issue
that could be filed against this repo.

## Why this framing matters

The obvious failure mode for a project like this is to reimplement a slightly worse version of
each dependency in the name of architectural purity, and then spend every subsequent year
maintaining that instead of solving the actual problem. **We are deliberately choosing integration
debt over reimplementation debt.** Integration debt is visible, testable, and shrinks as upstream
projects improve. Reimplementation debt compounds silently and makes you the maintainer of things
you never wanted to own.

A useful consequence: **LibreSeed should be small.** If this repository grows a storage engine, a
transport, or an inference path of its own, that is a signal something went wrong — not a sign of
progress.

## A notable convergence

Noema Atlas and Mesh LLM independently chose **iroh** as their P2P transport. We did not plan
that and are not claiming credit for it, but it is a strong signal the ecosystem is settling on a
common substrate — and it means the bridge between "get the weights" and "run the weights" is
shorter than it looks. LibreSeed is designed to sit on top of that convergence rather than beside it.

## On affiliation — read this before citing us

**Noema Atlas and Mesh LLM are independent projects. Neither has endorsed LibreSeed, and neither
is affiliated with it.** All integration work described in this repository is ours to do, against
their public interfaces. We will approach both communities before assuming anything about their
roadmaps, and nothing written here should be read as a commitment made on their behalf. If you are
a maintainer of either project and something here misrepresents your work, open an issue and we
will correct it.

## The measure of success

Not adoption of LibreSeed. The measure is that **a model published today is still fetchable,
verifiable, and runnable in ten years — whether or not this project still exists.**

If a successor does this better, the manifests should still resolve. That is why the formats are
boring on purpose.

---

See [`docs/ARCHITECTURE.md`](./docs/ARCHITECTURE.md) for the layer-by-layer design, what we are
explicitly not building, and the open problems we have not solved.
