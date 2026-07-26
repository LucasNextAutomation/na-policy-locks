# na-policy-locks

Canonical content hashes for policy modules that are **deliberately duplicated across two
private repositories** and must never drift apart.

This repository is public **on purpose**, and it contains nothing sensitive: only SHA-256
digests, a version string, and file paths. There is no code here, no configuration, and no
credential. Publishing it removes the need for a fetch token entirely — which matters,
because a token that expires makes both consumers' CI go red in a way that looks like a
broken test, and the documented remedy for a broken guard is too often to delete it.

## Why a third repository at all

`rag-escalation-policy.ts` (the RAG deterministic escalation predicate) exists in two
private repos — `command-center` and `nextautomation-mcp-server` — because they are
separate services with separate CI and no shared package registry.

The first attempt at keeping them identical pinned a hash **inside each repo, of that
repo's own copy**. That is self-referential: a one-sided edit turns the pin red, and the
failure message's own advice ("update the pin") is exactly the action that makes a diverged
file green again. It was defeated in review with a two-line change, in a way that left both
CI runs passing while the two copies behaved differently.

The hash therefore has to live somewhere **neither consumer can rewrite**. That is the only
job this repository does.

## How it is used

Each consuming repo's test suite fetches `rag-escalation-policy.lock.json` from here and
compares its local policy and fixture files against these digests. A one-sided edit turns
that repo red and stays red until both copies match and the canonical hash is re-minted
from a state where they already agree.

Regenerate with `scripts/rag-escalation-policy-lock.sh` in the workspace meta-repo. It
refuses to run while the two consumer copies differ, so the lock can never bless a
divergence.

## Contract

- **Append-only in spirit.** Changing a digest here changes what both services accept.
- Every change should accompany a real policy change in both consumers, in the same working
  session.
- If CI cannot reach this file it must fail **closed**, never skip.
