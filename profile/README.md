<p align="center">
  <a href="https://trueopen.ai">
    <img src="./assets/trueopen-lockup.png" width="420" alt="TrueOpen.ai">
  </a>
</p>

<h1 align="center">Verifiable and Private AI Inference</h1>

<p align="center">
  TrueOpen is an open GPU network for serving open-source models with
  verifiable computation and privacy protection.
</p>

<p align="center">
  <a href="https://trueopen.ai">Website</a> &middot;
  <a href="https://github.com/TrueOpen/docs/blob/main/content/assets/TrueOpen_Whitepaper.pdf">Whitepaper</a> &middot;
  <a href="https://github.com/TrueOpen/docs">Documentation</a> &middot;
  <a href="https://trueopen.ai/research.html">Research</a> &middot;
  <a href="https://trueopen.ai/roadmap.html">Roadmap</a>
</p>

---

## Get started

| Register a model | Register a GPU | Use the API |
| --- | --- | --- |
| Publish an open-source model and its Profile so the network can serve and verify it. | Bring a GPU node online as a Worker or Verifier and earn from the tasks it serves. | Submit AI tasks from your application and read verified results. |
| [Register a model →](https://github.com/TrueOpen/docs/blob/main/content/providers/model-and-node-activation.md#1-register-the-profile) | [Register a GPU →](https://github.com/TrueOpen/docs/blob/main/content/providers/quickstart.md) | [Use the API →](https://github.com/TrueOpen/docs/blob/main/content/developers/application-integration.md) · [SDK](https://github.com/TrueOpen/trueopen-sdk) |

## What we are building

An open GPU network for open-source models comes down to two problems. Everything else in the protocol exists to serve them.

| 1. Verification: validity and cost | 2. User privacy protection 🛡️ |
| --- | --- |
| Prove that remote inference used the agreed model, precision, and computation, while paying for only a fraction of the compute. | Keep who submitted a task and what it contained away from everyone who does not need it, without weakening verification or accountability. |

Open-source model weights are only the beginning. Users also need confidence that remote computation was performed as agreed, without giving up control of their identity or their data.

## 1. How verification works

The [whitepaper](https://github.com/TrueOpen/docs/blob/main/content/whitepaper.md) describes four ways to check execution. A Gateway can stream output before an audit. The provider commits its result and evidence before the random selection. The registered Profile determines the method.

- **Logprob verification (LMCV)** compares a replay of the fixed token path against registered criteria. Independent Checkers commit before revealing their results. Two matching votes out of three illustrate one possible panel.
- **Cryptographic verification (SLP)** binds the boundaries of a fixed-point computation before proving the anchors and selected interior chunks. A sampled proof covers only the selected computation.
- **Asynchronous sampled recomputation** checks selected steps.
- **Hardware TEE attestation** relies on a hardware trust chain. A Gateway TEE alone cannot attest GPU execution.

**Measured cost** (single runs; conditions in the linked reports):

| What | Result | Conditions |
| --- | --- | --- |
| One Logprob verification replay | 0.85%–8.42% of generation time | Qwen3-8B and Qwen3-32B, 1,024–8,192 output tokens |
| Three Logprob verification replays combined | 1.9%–14.8% of generation time | Separate Qwen2.5-7B run, 1,000 output tokens, 50–8,000 input tokens |
| LMCV model identity | Same-model BF16 replays stay in a narrow band across 6000ws / H100 / 4090 / L4; FP8, AWQ and smaller substitutes separate on p99, rank-delta and top-*k* overlap; MoE layer-0 routing reaches TPR 1.000 with zero false passes at threshold 0.060 | Qwen3-32B, Qwen3-8B, Qwen3.6-35B-A3B |
| SLP on Llama-2-70B | Seal 163 boundaries + prove 5 chunks: 1,259 s; proof 4.34 MiB; verify 46 s with no access to weights | 256-thread CPU server, 2 TB RAM, context 8, 3 sampled chunks + 2 anchors |
| SLP sampled vs. full proof | s = 5: 22% of full proving time, 6.8% of proof size, 9.6% of verification time | TinyLlama-1.1B, 47 chunks, host CPU |
| SLP batching | 12 concurrent requests in one proof: 181.9 s, ≈ 6.5× cheaper than separate proofs | TinyLlama-1.1B, slot length 16 |
| SLP detection limit | Single-audit detection = sampling coverage (1.9% at 70B with s = 3); a post-sealing beacon removes the Fiat–Shamir grinding attack | analytical + measured |

These replay measurements compare batch-one compute time. Total serving cost also depends on the audit rate, the number of Checkers and commitment overhead. Detection depends on both selection and conditional coverage.

Reports and code: [LMCV paper](https://github.com/TrueOpen/lmcv-experiments/blob/main/paper/LMCV.md) · [LMCV experiments and tools](https://github.com/TrueOpen/lmcv-experiments) · [SLP paper (arXiv:2609.27367)](https://arxiv.org/abs/2609.27367) · [SLP experiment report](https://github.com/TrueOpen/slp-experiments/blob/main/REPORT.md) · [SLP raw data](https://github.com/TrueOpen/slp-experiments) · [Verification overview](https://trueopen.ai/verification.html)

## 2. How user privacy works

The design separates payment privacy, content access and execution verification. A Gateway relays requests in a trusted execution environment and temporarily holds encrypted audit credentials. After the audit period and final settlement it purges those credentials. Ordinary GPU Nodes and selected Checkers may need plaintext. Standard software clears local content caches, but cannot guarantee deletion by a malicious host.

Users can fund escrow transparently or, in the proposed private mode, with a zero-knowledge payment proof. A prompt can still identify its author. Check the [V1 scope](https://github.com/TrueOpen/docs/tree/main/content/protocol/v1) and actual deployment before sharing sensitive data.

## Explore TrueOpen

- [Whitepaper (PDF)](https://github.com/TrueOpen/docs/blob/main/content/assets/TrueOpen_Whitepaper.pdf)
- [Whitepaper (web)](https://github.com/TrueOpen/docs/blob/main/content/whitepaper.md)
- [Protocol documentation](https://github.com/TrueOpen/docs)
- [Verification research](https://trueopen.ai/verification.html)
- [Seal, Then Sample: Sampled Layerwise Proofs for Verifiable LLM Inference from GPT-2 to 70B (arXiv:2609.27367)](https://arxiv.org/abs/2609.27367)
- [Research and experimental reports](https://trueopen.ai/research.html)
- [End-to-end task flow](https://trueopen.ai/task-flow.html)
- [Performance and scaling](https://trueopen.ai/scaling.html)
- [Development roadmap](https://trueopen.ai/roadmap.html)

## Current status

TrueOpen is in active research, protocol design, and development.

The paper describes the design. The TEE-isolated Gateway, shielded payments and post-settlement credential purging are design features. Do not assume that the current network or hosted services provide them. Check the applicable version and deployed service for current features.

## Build with us

We welcome contributors with experience in:

- AI inference and model verification
- Distributed GPU systems
- Applied cryptography and privacy
- Blockchain and consensus protocols
- SDKs, developer tooling, and infrastructure

Start with the [documentation](https://github.com/TrueOpen/docs), then open an issue to share a question or proposal.

## Security

TrueOpen will never ask for your wallet seed phrase or private key.

Use only links published on [trueopen.ai](https://trueopen.ai) and repositories under the [TrueOpen](https://github.com/TrueOpen) organization.

---

<p align="center">
  <a href="https://trueopen.ai">trueopen.ai</a> &middot;
  <a href="mailto:service@trueopen.ai">service@trueopen.ai</a>
</p>
