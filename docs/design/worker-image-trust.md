# Building worker images without giving agents release authority

Status: proposed

Date: December 11, 2026

**Decision requested:** Let an agent propose a worker recipe and build a candidate image. Do not let the agent, its builder, or the resulting worker approve a release or enroll another machine. Start with one disposable VM and one Guppi worker image before extending this to OCI containers or bare metal.

The [initial architecture](initial-architecture.md) separates deterministic provisioning from agent-assisted onboarding. This proposal covers the handoff between them: how the fleet decides which image it can boot and which instance can receive credentials. It does not require passwordless sudo on the physical hosts.

## What isolation does and does not buy

Suppose a recipe installs the right versions of Node and Guppi but also enables an unrequested startup service. The build succeeds and `guppi probe` passes. A VM can protect the builder host from that build; it cannot protect future workers from what was copied into the image. A reproducible build can reproduce the unwanted service exactly. A signature identifies the release authority, not the intent of the software it signed.

Treat the recipe, candidate image, and its self-reported test results as untrusted. For v1, trust the human release owner, the protected verification and signing policy, and the provisioner that controls the test hypervisor. Compromise of those authorities is outside what this design can detect on its own.

## From recipe to enrolled worker

| Step | Who acts | What must be true before the next step |
| --- | --- | --- |
| 1. Propose | The agent opens a PR with a small declarative recipe diff. | Pin the base image, packages, tool downloads, and first-boot payloads to reviewed versions and digests or signed snapshots. A later fetch of `latest` is not covered by the review. The agent cannot merge its own baseline change or change the required checks, allowlists, or release workflow. |
| 2. Build a candidate | A fresh, disposable build VM runs the recipe. Root inside this guest is acceptable. | Its identity can write only to staging. Give it no host Docker socket, host home mounts, forwarded SSH agent, production tailnet access, enrollment secrets, or signing keys. Limit network access to approved input sources. Destroy the guest after the build and record the recipe commit, input hashes, and output digest. |
| 3. Verify independently | A separate clean builder rebuilds the reviewed commit. A verifier outside the candidate checks the output. | Compare digests when the format is reproducible. Otherwise inspect the **actual release artifact** against the reviewed baseline: filesystem contents and permissions, packages, accounts and authorized keys, enabled services, and first-boot configuration. Boot it on an isolated network with no real credentials. Check Guppi health, reachable listeners, and network traffic observed from outside the guest. Keep the report bound to the exact digest tested. |
| 4. Promote | A human release owner reviews the recipe diff and the evidence for that digest. A separate signing job promotes it. | Only that job can sign and write to the release store. It signs the approved digest and its recipe and verification references; it never runs code from the candidate. A changed artifact needs new evidence and approval. The provisioner rejects unsigned, revoked, or unapproved digests, even if they have a familiar tag. |
| 5. Enroll | The provisioner launches the approved bytes. An enrollment broker checks the launch and the instance's identity. | For the VM pilot, use a trusted hypervisor launch record binding the digest to an instance ID, plus a short-lived, single-use enrollment challenge delivered only to that instance. Check both before issuing a scoped identity. A worker reporting its own hash, or presenting a copy of the public image signature, proves neither what booted nor who is calling. |

Keep the builder, verifier, signer, and enrollment broker separate by **authority**, not just by job name. PR code can run in a disposable verifier guest, but not in the process that decides whether a check passed or can access signing credentials. Protect changes to that policy independently of recipe PRs; Guppi's normal auto-merge path must not be a way around human review.

## Credentials and recovery

Ship no GitHub credentials, Copilot login, Tailscale state or reusable join key, SSH host private keys, or AHP connection token in the base image. Generate host-specific keys and tokens per instance. After enrollment, issue only the repo and network access the worker needs. Keep repository automation and user-licensed Copilot authentication separate, as the initial architecture describes. Never grant a worker permission to sign images, approve enrollment, or mint credentials for another worker.

Keep a record mapping instance IDs to image digests and credential grants. To contain one suspect worker, quarantine it and revoke its grants. For a suspect release, block its digest from new launches **and** enrollment, find and quarantine existing instances of it, revoke their credentials, and reprovision from a previous still-approved digest. Changing an image tag does not disable a running copy.

## First milestone: one credential-free Guppi VM

Use an isolated guest on one existing host. Keep production credentials and the production enrollment endpoint out of the pilot; use a test signer and a broker that can issue only a test identity. No physical-host sudo grant to the agent, production deployment, or automatic fleet rollout is part of this milestone.

| Acceptance check | Expected result |
| --- | --- |
| Boot the reviewed candidate in the test network. | Guppi answers a loopback AHP probe. The verifier records the expected services, listeners, and destinations against the digest. After human approval, only the matching test instance can claim one test identity. |
| Present an unsigned image, or substitute different bytes under the approved tag. | The provisioner refuses the launch. A separate attempt to enroll without a matching trusted launch record receives no identity. |
| Add a harmless, unapproved startup service to a test recipe but keep the Guppi health check passing. | The independent service-baseline check fails, the signer cannot promote that digest, and the agent cannot change the check to make it pass. |
| Replay a used challenge from a second instance, then revoke the first instance. | The broker refuses the replay. The first instance loses access, while another approved worker's grants remain valid. |

**Before extending the pilot:** Decide who owns release policy and signer recovery, which build differences the verifier may accept, and what trusted launch evidence replaces the hypervisor record on each substrate. An OCI digest pins container contents but doesn't authenticate the machine running them. For physical hardware without a trusted boot measurement, keep enrollment manual or pending rather than treating a phone-home request as proof.
