<p align="center">
  <a href="https://trueopen.ai">
    <img src="./assets/trueopen-lockup.png" width="420" alt="TrueOpen.ai">
  </a>
</p>

<h1 align="center">Open GPU network. Verifiable inference. Revenue for open-model creators.</h1>

<p align="center">
  一个提供可验证推理的开放算力网络，为开源模型作者创造收入
</p>

<p align="center">
  <a href="https://trueopen.ai">Website</a> &middot;
  <a href="https://github.com/TrueOpen">GitHub</a> &middot;
  <a href="https://huggingface.co/datasets/TrueOpenAI/lmcv-experiments">Hugging Face</a> &middot;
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

TrueOpen studies two verification mechanisms with different guarantees. Logprob verification compares probability-related measurements at every generated position along a fixed input/output token path; it is not a cryptographic proof of every operation or of answer correctness. Cryptographic verification proves selected chunks after commitments are sealed; its guarantees cover the proven chunks, not the entire computation. The published design excludes proof-based sampling from V1; the website identifies it as planned and not enabled.

- **Logprob verification** (中文：**logprob 验证**; called Logprob Majority-Consensus Verification, LMCV, in the paper) — three independently selected Verifiers each run one parallel teacher-forced prefill over the Worker's `input + output`, check every token's log-probability, rank and top-*k* membership (plus layer-0 expert routing for MoE models), commit their results, then reveal. Two matching results form the verdict.
- **Cryptographic verification** (中文：**密码学验证**; called Sampled Layerwise Proofs, SLP, in the paper) — for fixed-point quantized models, the Worker commits every layer-group boundary before random sampling; the two end chunks and a random sample of inner chunks are proven cryptographically. The verifier checks the proof without the model weights and can escalate to a full proof over the same commitments.

**Measured cost** (single runs; conditions in the linked reports):

| What | Result | Conditions |
| --- | --- | --- |
| One Logprob verification replay | 0.85%–8.42% of generation compute time for 1,024–8,192 output tokens | Qwen3-8B on RTX 4090 and Qwen3-32B on H100 NVL; BF16, vLLM 0.29.0, batch 1. Long inputs with short outputs can make verification slower; this is not a total production-cost ratio. |
| Three Logprob verification replays (separate experiment) | Combined replay compute time is 1.9%–14.8% of one generation | Qwen2.5-7B base, FP16, RTX PRO 6000 Blackwell 96 GB, vLLM 0.20.1, batch 1, fixed 1,000-token output and 50–8,000 input tokens. Not the Qwen3 experiment multiplied by three, and not an end-to-end three-Verifier service measurement. |
| Logprob verification model identity | Same-model BF16 replays stay in a narrow band across 6000ws / H100 / 4090 / L4; FP8, AWQ and smaller substitutes separate on p99, rank-delta and top-*k* overlap; MoE layer-0 routing reaches TPR 1.000 with zero false passes at threshold 0.060 | Qwen3-32B, Qwen3-8B, Qwen3.6-35B-A3B |
| Cryptographic verification on Llama-2-70B | Seal 163 boundaries + prove 5 chunks: 1,259 s; proof 4.34 MiB; verify 46 s with no access to weights | 256-thread CPU server, 2 TB RAM, context 8, 3 sampled chunks + 2 anchors |
| Cryptographic verification: sampled vs. full proof | s = 5: 22% of full proving time, 6.8% of proof size, 9.6% of verification time | TinyLlama-1.1B, 47 chunks, host CPU |
| Cryptographic verification batching | 12 concurrent requests in one proof: 181.9 s, ≈ 6.5× cheaper than separate proofs | TinyLlama-1.1B, slot length 16 |
| Cryptographic verification detection limit | Single-audit detection = sampling coverage (1.9% at 70B with s = 3); a post-sealing beacon removes the Fiat–Shamir grinding attack | analytical + measured |

Cost and security depend on the configuration. Teacher-forced prefill can be cheaper than sequential generation, but the measured ratio varies with model, hardware, input length and output length. Two-of-three agreement is a verdict threshold, not a reason to count only two replay costs. Sampled proofs reduce the work proved, with correspondingly limited detection coverage. Economic deterrence additionally requires unpredictable sampling, enforceable penalties and a negative expected gain from cheating: (1 − P)G − PD < 0, where P is detection probability, G is extra cheating gain and D is net loss when caught. Low per-audit detection alone does not establish this condition.

Reports and code: [Logprob verification paper (LMCV)](https://github.com/TrueOpen/lmcv-experiments/blob/main/paper/LMCV.md) · [Logprob verification experiments and tools](https://github.com/TrueOpen/lmcv-experiments) · [Cryptographic verification paper (SLP; arXiv:2609.27367)](https://arxiv.org/abs/2609.27367) · [Cryptographic verification experiment report](https://github.com/TrueOpen/slp-experiments/blob/main/REPORT.md) · [Cryptographic verification raw data](https://github.com/TrueOpen/slp-experiments) · [Verification overview](https://trueopen.ai/verification.html)

## 2. How user privacy works

Privacy has two layers: hiding *who* paid for a task, and hiding *what* the task contains. Service nodes stay publicly accountable in both.

**Identity: a shielded pool and per-task keys**

- Users deposit into a shared shielded pool and hold private notes. To fund a task, the user submits a zero-knowledge proof of spending authority and value conservation without revealing which note is spent; a unique nullifier prevents double spending.
- When a task is accepted, its budget moves into escrow and change returns to the pool as new private notes; refunds at settlement return the same way, without the user coming online. Challenge bonds and verification budgets can also be paid from the pool.
- The SDK creates a fresh control key and encryption recipient key for every task, and relayers submit transactions, so tasks never share a long-term user key or an on-chain session. Private mode also routes traffic through relays so the user's network origin is not tied to the request.
- The model, budget, fees, execution status, and Worker, Verifier, and Builder identities stay public, and verification, settlement, and penalty rules are unchanged.

**Content: optional encryption with phase-based key delivery**

- Inputs and outputs are encrypted with authenticated encryption before upload. Builders store and relay only ciphertext; the project team, storage nodes, and other organizations cannot decrypt content through identity or administrative privilege.
- Keys are never given to candidates. After the Worker is chosen with future-block randomness, the SDK wraps the data key for that Worker's authenticated encryption key; outputs are encrypted and decrypted chunk by chunk as they stream.
- Verifiers receive the input, output, and token-record keys only after they are selected, and the key to the Worker's own comparison values only after they have committed, so encryption does not open a path to copying results.
- Integrity is checked without decryption: Builders verify stored and streamed bytes against ciphertext commitments, while the SDK and Verifiers check content commitments after decrypting. Worker signatures, not the AES-GCM tag, bind each streamed chunk.

**Who can see what**

| Participant | Access |
| --- | --- |
| Public | Authorization records, commitments, and settlement records; no task content |
| Builder | Ciphertext it stores and relays |
| Selected Worker | The plaintext input it needs and the output and evidence it produces |
| Selected Verifier | The data needed to verify; the Worker's comparison values only in the reveal phase |
| Authorized reviewer | Data within a dispute's scope; opening a challenge alone grants no decryption right |

**Limits we state up front.** Encryption cannot hide the input from the Worker that runs it, cannot revoke plaintext an authorized node has already read, and does not hide metadata such as data length and timing. Public deposit and withdrawal amounts and times may still offer linking clues. Users who choose encryption must keep their SDK online until verification ends to deliver keys on time. Commitments and settlement records stay on-chain permanently, and stored data is kept until its on-chain cleanup height.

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

Specifications and interfaces may evolve as verification methods, privacy mechanisms, and network coordination are tested. The shielded pool and content encryption are specified in the whitepaper and under development; the current test network runs without them. Production network access and compatible wallet integrations are not yet generally available.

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
