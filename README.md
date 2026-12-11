# von-neumann

Self-bootstrapping machine and worker provisioning for agent hosts (such as `guppi` and its Agent Host Protocol runtime).

Named after the theoretical self-replicating spacecraft—popularized in the *Bobiverse* books—that travels to new environments and builds copies of itself from local resources.

## Status

Research and initial design. No production code yet.

## Documents

- [Initial Architecture and Research](docs/design/initial-architecture.md): Goals, soundness evaluation, two-layer bootstrap model, credential and isolation gaps, and open design questions.
- [Worker image trust proposal](docs/design/worker-image-trust.md): How an agent can build a candidate without gaining the authority to sign it, release it, or enroll another worker.
