# Contributing to LibreSeed

LibreSeed is pre-alpha. That makes this an unusually good time to contribute, because the
decisions that are hardest to change later are being made right now.

**Architecture arguments are worth more than code at this stage.** If you think a layer is
wrong, open an issue and say why. That is a contribution, and today it is the highest-value one
available.

## Ways to help that don't require writing Rust

- **Argue with the design.** Read [`docs/ARCHITECTURE.md`](./docs/ARCHITECTURE.md), especially
  §4 (open problems) and §3 (what we're not building). Tell us where we're wrong.
- **Bring domain knowledge.** Nostr relay behaviour, Filecoin deal economics, IPFS chunking for
  multi-gigabyte files — each of these has an open question we cannot answer from first
  principles.
- **Improve the docs.** "This paragraph is confusing" is a real issue, and we will treat it as
  one. Documentation is a labelled good-first-issue area on purpose.
- **Test assumptions.** Several open problems are empirical. Measurement beats opinion.

## Getting started with code

The CLI does not exist yet — the skeleton issue is deliberately unclaimed so a contributor can
set its shape. The Nostr schema and the catalog generator can both be developed independently of
the client**, so you don't need to wait for it.

1. Comment on the issue before starting substantial work, so effort isn't duplicated.
2. Fork, branch from `main`, keep changes focused.
3. Open a PR describing **what problem it solves**, not only what it changes.
4. Small PRs get reviewed faster. A 2,000-line PR touching four layers will sit.

## Design principles a PR should respect

These are load-bearing. A change that violates one needs to argue for the violation explicitly:

1. **Content addressing is the identity.** Names point at hashes; hashes are never derived from names.
2. **Verification fails closed.** Never "downloaded but flagged." Unverified bytes are not usable bytes.
3. **No required server.** Every feature must degrade to something one person can run offline.
4. **Boring, archivable formats.** If LibreSeed disappears, the data must outlive it.
5. **Don't reimplement a dependency.** If IPFS, Nostr, Atlas, or Mesh LLM already does it, integrate.

## Commit and PR conventions

- Present-tense, imperative commit subjects (`add manifest signature verification`).
- Reference issues with `#N`.
- No AI-generated PR descriptions that don't match the diff. We will notice, and it wastes review time.

## Security

**Do not open a public issue for a security problem.** See [`SECURITY.md`](./SECURITY.md).
Verification bypass and manifest forgery are the two classes we care most about.

## Conduct

[`CODE_OF_CONDUCT.md`](./CODE_OF_CONDUCT.md) applies to every space this project occupies.

## Licensing of contributions

Contributions are accepted under [Apache-2.0](./LICENSE), including its patent grant. By opening
a PR you confirm you have the right to submit the work under that license.
