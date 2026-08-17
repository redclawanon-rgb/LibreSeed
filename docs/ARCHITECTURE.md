# Architecture

**The thesis of this document: LibreSeed's main design decision is what it refuses to build.**

Nearly every capability LibreSeed needs already exists in a mature, maintained project. The
failure mode for a project like this is to reimplement a worse version of each one in the name
of coherence, and then spend all its effort maintaining that. We are deliberately choosing
integration debt over reimplementation debt.

---

## 1. What already exists, and who does it better

| Capability | We use | Why not build it |
| --- | --- | --- |
| Content-addressed storage | **IPFS** | CIDs, chunking, and dedup are solved. A new addressing scheme fragments the ecosystem for no gain. |
| Long-term durability | **Filecoin** | Actual economic guarantees for cold storage. We cannot pay people to keep bytes; a storage market can. |
| Hot-path bandwidth | **BitTorrent**, **iroh** | Swarm distribution is a 20-year-old solved problem, and iroh is where this ecosystem is converging. |
| Verified multi-source fetch | **[Noema Atlas](https://atlas.noemaai.com/)** | Already pulls across HF, HTTPS, iroh, and BitTorrent, verifies whole files, and quarantines mismatches. |
| Decentralized inference | **[Mesh LLM](https://github.com/Mesh-LLM/mesh-llm)** | Layer-split pipeline execution over iroh is genuinely hard and genuinely done. |
| Identity + discovery | **Nostr** | Signed events over replaceable relays, no accounts, no DNS, no central index. |
| Local runtimes | **llama.cpp**, **Ollama**, **LM Studio** | The last mile is competitive and healthy. We should be invisible here. |

**What is actually missing** is narrower than we first claimed, and the first version of this
document got it wrong. See the correction below.

### Correction (2026-08-17)

We originally listed "a manifest format" and "a discovery layer" as missing. We then read the
code. Both exist:

- **Atlas** ships a v1.0 signed manifest spec (`docs/manifest-spec.md`): canonical JSON, Ed25519,
  self-verifying because the publisher key is embedded before canonicalization, carrying model
  identity, license with an explicit `redistribution` field, and permitted fetch sources. It also
  ships `crates/registry` to publish and resolve them.
- **Mesh LLM** ships a full Nostr subsystem — `network/nostr/{discovery,publish,keys,contracts,model_packs}.rs`
  with an integration test — including Nostr discovery of model packs.

So the two things we said we would build are the two things our chosen collaborators had already
built. That is an embarrassing error and it is corrected here rather than quietly.

**What survives as genuinely unowned:**

1. **Durability.** Distribution is solved; *archival* is not. Nothing turns "several peers have it now" into "this resolves in five years." Filecoin deals, renewal, and expiry warning are unowned.
2. **Cross-format interop.** Atlas manifests and Mesh model packs are mutually invisible. A bridge that lets one be announced and resolved in the other's world is real work nobody is doing.
3. **Redundancy as a visible, checkable fact.** Seeder counts and deal status surfaced honestly, so fragile models look fragile.

Everything else in this document should be read against that narrower scope. Sections describing
a LibreSeed-native manifest or discovery layer are **superseded** by the interop framing above and
are being rewritten.

---

## 2. Layers

### Storage — bytes that cannot be quietly changed

Weights are added to IPFS and addressed by CID. The CID *is* the model's identity: a mutated
file is a different model by construction, not by policy. Durability comes from Filecoin deals;
hot-path bandwidth comes from BitTorrent and iroh swarms, because IPFS gateway retrieval alone is
not a realistic way to move a 40GB file.

**Large-file reality:** naive IPFS chunking of multi-gigabyte weights produces pathological DAGs
and poor retrieval. Chunking strategy is a real open question, tracked as a design issue rather
than assumed away.

### Discovery — finding models without asking anyone's permission

Publishers emit signed Nostr events. Three event classes:

- **Manifest** — model identity, CID, size, format, license, layer map, publisher pubkey
- **Seeder announcement** — "this pubkey is serving this CID," with transport hints
- **Revocation / supersession** — "this manifest is withdrawn or replaced," signed by the original key

Relays are dumb, replaceable, and plural. Losing any relay loses nothing but reach; the manifest
is still valid, still verifiable, and still resolvable from any other relay or from cache.

**Important limit:** Nostr gives us *authenticity* (this publisher signed this) and *availability*
(many relays), not *truth*. A signed manifest does not mean the model is good, safe, or legally
distributable. It means you know who published it, and that the bytes match what they published.

### Client — local-first, fails closed

The `libreseed` CLI resolves a name or CID to a manifest, fetches bytes over the fastest available
transport, and verifies before the file is usable. Verification failure is a hard error — never a
warning, never "downloaded but flagged." The client works fully offline against its local cache;
the network is an optimization, not a dependency.

### Catalog — browsable without a backend

A static, reproducible index generated from relay events. Anyone can build it, anyone can host it,
and two people building it from the same relay set should get byte-identical output. It is a
*view*, never a source of truth — deleting every catalog changes nothing about what exists.

### Inference Bridge — the payoff

Resolves a manifest into the fetch plan a runtime actually wants. For **Mesh LLM** specifically,
that means a per-layer plan: a node hosting layers 12–18 should fetch exactly those layers,
verified individually, and nothing else. This is why the manifest carries a layer map rather than
a single blob hash — a design decision made *because* Mesh LLM's architecture demands it, which is
a good example of integration shaping our core format rather than being bolted on later.

---

## 3. What we are not building

Saying no here is load-bearing. Each of these is a plausible-sounding feature that would change
what this project *is*:

- **No token, no chain, no fundraise.** Filecoin already provides a storage market. Adding a token would make LibreSeed a financial product with a side of file distribution, and would replace "does this work?" with "is this going up?" as the project's center of gravity.
- **No hosted service.** The moment there is an official LibreSeed server, it becomes the single point of failure and the single point of pressure the project exists to eliminate. If we ever run infrastructure, it must be provably optional.
- **No moderation layer, and no pretense of neutrality about that choice.** We do not host, rank, or curate. Seeders choose what to seed and are responsible for it under their own jurisdiction's laws; publishers are identifiable by pubkey; the revocation event exists so a publisher can withdraw their own work. This is a deliberate design position with real consequences, not an oversight, and it is the right one for an availability layer — but "we built a tool" has never been a complete ethical answer, and we should not pretend it is. Judgement lives with the humans running nodes, and the protocol should give them the information to exercise it.
- **No competing model hub.** Hugging Face is good at what it does. LibreSeed should make HF *less load-bearing*, not less useful. Mirroring from HF is a first-class use case.
- **No new inference engine.** llama.cpp exists. Mesh LLM exists.
- **No custom crypto.** Standard signatures, standard hashes, boring choices, reviewable by people who did not write them.

---

## 4. Honest open problems

Listed because a design doc that only contains solved problems is marketing.

1. **Seeding incentives.** Filecoin covers cold durability. Nothing currently makes a person seed a 40GB file on their home connection. Unsolved; possibly unsolvable without money, and we have chosen not to introduce money.
2. **IPFS chunking for huge weights.** Needs measurement, not assumption.
3. **Sybil resistance in seeder announcements.** Anyone can claim to seed anything. Announcements are hints to be verified, never trusted — but a swarm full of fake seeders is a real degradation vector.
4. **Publisher key loss.** Nostr key rotation is awkward. If a publisher loses their key they cannot revoke or supersede their own manifests, ever.
5. **Manifest spam.** Relays will need policy. That policy is a censorship surface, which is uncomfortable given the project's premise, and pretending otherwise would be dishonest.
6. **Layer-map portability.** Mesh LLM's split strategy is its own; a layer map that only serves one runtime is a coupling risk we are accepting for now and should revisit.

---

## 5. Interoperation posture

Noema Atlas and Mesh LLM are **independent projects that have not endorsed LibreSeed**. Our plan
is to build against their public interfaces and approach both communities before assuming anything
about their roadmaps. Concretely:

- We do not fork them.
- We do not require them — LibreSeed must be useful with plain IPFS and llama.cpp alone.
- We do not speak for them, and no document here should be read as a commitment on their behalf.
- Where our formats can match theirs, they should. Gratuitous divergence is a bug.

The measure of success is not adoption of LibreSeed. It is that a model published today is still
fetchable, verifiable, and runnable in ten years — **whether or not this project still exists.**
