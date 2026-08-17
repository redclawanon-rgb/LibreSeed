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

## What is genuinely missing — and is therefore ours to build

1. **A manifest format** binding a model's identity to its bytes, publisher, and layer map.
2. **A discovery layer** making models findable with no hub — signed Nostr events over plural relays.
3. **A persistence policy** turning "someone has a copy" into "this will resolve in five years."
4. **A bridge** handing verified weights to an inference runtime without a second download.

That is the entire scope. Everything else belongs to someone else, is credited, and is depended on.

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
