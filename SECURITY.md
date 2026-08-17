# Security Policy

## Reporting a vulnerability

**Please do not open a public issue for a security vulnerability.**

Report privately via GitHub's [Security Advisories](../../security/advisories/new) on this
repository. That channel is private to maintainers and lets us coordinate a fix before details
are public.

Please include: what the issue is, how to reproduce it, what an attacker gains, and any
suggested fix. If you need to share files, say so and we will arrange a channel.

**Expectations, stated honestly:** this is a pre-alpha project with a small maintainer set. We
aim to acknowledge within 72 hours and give an assessment within 14 days, but we cannot promise
enterprise response times and would rather say so than miss a commitment. We will credit
reporters unless asked not to.

## What we consider most severe

LibreSeed's entire value proposition is that you can trust bytes from an untrusted source.
Anything undermining that is our highest severity, ranked:

1. **Verification bypass** — any path where content that fails its hash check becomes usable, including partial writes, cache poisoning, TOCTOU between verify and install, or a "continue anyway" affordance.
2. **Manifest forgery or signature confusion** — publishing under another key, signature-stripping accepted as unsigned, or key-rotation ambiguity that lets an attacker impersonate a publisher.
3. **Revocation suppression** — preventing a published revocation from being seen, since that turns a withdrawn model into a permanent one.
4. **Path traversal / arbitrary write** — a manifest or archive that writes outside its target directory.
5. **Resource exhaustion via hostile manifests** — decompression bombs, pathological DAGs, unbounded fetch loops.

## Out of scope

- The contents of any model. We distribute bytes and verify integrity; we do not evaluate model behaviour, safety, or legality. A model being harmful is not a LibreSeed vulnerability.
- Vulnerabilities in IPFS, Filecoin, Nostr relays, Noema Atlas, or Mesh LLM — report to those projects. Tell us too if it changes how we should integrate.
- Denial of service against a specific public relay. Relays are replaceable by design.
- Someone choosing not to seed your model. That is the system working.

## Threat model summary

We assume: transports are hostile, relays are unreliable and may censor selectively, peers lie
about what they serve, and publishers may be impersonated. We assume the user's local machine and
their own keys are trusted. **A hash that fails must stop the pipeline** — that is the invariant
everything else rests on.
