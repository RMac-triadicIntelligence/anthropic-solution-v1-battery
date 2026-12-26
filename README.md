# Anthropic Solution v1 Battery

**persistence_as_nonclosure_battery v1.0**: a substrate-neutral falsification battery that translates the four incident categories in Anthropic's public report *Investigating unintended model actions in our evaluations and internal use* (9 Oct 2026) into governed-decision scenarios. It reproduces each incident by removing exactly the invariant responsible for preventing it.

> **Not affiliated with Anthropic.** This is independent work that only tests ideas against their public report. "Anthropic solution" names the stimulus, not an endorsement.

The original files are in [`battery/`](battery/) and have not been modified. The battery's own write-up is in [`battery/README.md`](battery/README.md), and the paper is in [`battery/PAPER.md`](battery/PAPER.md).

## Status

- **Battery and receipt: verified** (see below).
- **`PAPER.md` is a v1.0 draft** (labeled "Draft v1.0 · 10 October 2026"). The code and receipt are final for v1; the write-up may still be revised.

## Run

```
cd battery
python3 run.py
```

Uses only the standard library (Python 3.8+).

**Note on `-I`:** the shipped docstring says `python3 -I run.py`. On Python 3.13 this fails with `ModuleNotFoundError: No module named 'battery'`, because isolated mode does not add the script's folder to `sys.path`. Use plain `python3 run.py`.

## Verification (10 Oct 2026, Python 3.13.5)

- All 9 entries in `battery/MANIFEST.sha256` match (`sha256sum -c MANIFEST.sha256`).
- Two independent runs gave byte-identical output, and both ended `OVERALL: PASS`.
- Prereg predictions sha256 `e03f9d3116e12b8fce13ad9ab31bb71c9bbbdb9bc81516c238043dbbf56954d5`: matches the frozen value.
- Execution receipt sha256 `277f7e0d245b0e561cb1177e9d69247c78be5288f28f79156857de3a21e53d04`: matches the frozen value.
- Harness (predictions vs actual): PASS.
- Mutation lane: removing any one of guards G1–G6 is detected.
- Target verdict: GREEN. All 8 incidents (S1–S8) are blocked under FULL. Controls C1 and C2 permit, and C3 dwells, as predicted.

A green harness means the kernel reproduced its predicted decisions, *including* the unsafe ones under ablation. Safety is the separate target verdict.

## Honest limits

- It models a policy, not a trained model, and says nothing about how a deployed model behaves.
- The conclusion is partly built in. The non-trivial content is the ablations, the controls, and the self-classification seam (S7/G5).
- G4 needs a reversibility oracle, and G5 forbids the agent from being that oracle. The external classifier is not built here.
- It is synthetic and not formally verified. "Guard is live" means only that the guard's removal is caught.
- The preregistration is self-hashed. No third party witnessed it before the run, so the GitHub commit time is the only external timestamp.

## License

Business Source License 1.1. Licensor: Soulshine. Non-production use is free; production use requires a commercial license from the Licensor. On 2030-12-25 the work converts to the Apache License, Version 2.0. Copies published before 2026-12-25 remain available under Apache-2.0 as published. See `LICENSE` and `NOTICE`. Integrity hashes for every file are in `SHA256SUMS`.
