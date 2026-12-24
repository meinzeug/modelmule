> Status: APPROVED by the operator 2026-12-25. Pilot scope only; see acceptance criteria in section 7.

# ModelMule Peer Node Pilot — Spec

Goal: one self-serve installer that turns a stranger's spare hardware into a
receipted, paid drafting peer for the estate, capped at 80% capacity, chosen
through a wizard that finds hardware the owner didn't know they had.

## 1. The join flow (first-run wizard)

1. User picks the packaging: **Docker** (Linux hosts, recommended), **VM**
   (Windows/macOS hosts, OVA + VirtualBox/UTM), or **native** (Apple Silicon,
   Metal worker).
2. The wizard runs the **hardware scan** and prints what it found, in plain
   language, e.g.:
   - "Found: NVIDIA RTX 3060 12GB (idle 97% of the time)"
   - "Found: Intel Arc A380 6GB on Thunderbolt eGPU"
   - "Found: AMD RX 6600 8GB (Vulkan)"
   - "Found: 32GB RAM, 8 cores (CPU fallback)"
3. The user toggles what to share. The sales-pane rule applies: **the toggle
   moves a readout instantly** (projected tokens/day + estimated earnings).
4. The worker starts with a hard **80% cap** and an **idle-first scheduler**:
   it yields instantly when the owner's own apps touch the device.
5. The node registers with the estate relay and appears in the ledger as a
   peer with its verified receipts.

## 2. Hardware scan matrix

| Device | Path | Detection | Worker role |
|---|---|---|---|
| NVIDIA (CUDA, sm_60+) | `nvidia-smi` | driver present, VRAM, load | drafter (llama.cpp CUDA / vLLM) |
| AMD (ROCm or Vulkan) | `rocm-smi` / `vulkaninfo` | device props | drafter (Vulkan build) |
| Intel Arc / iGPU | `vulkaninfo` / `intel_gpu_top` | device props | drafter (Vulkan build) |
| eGPU (Thunderbolt) | PCI tree + `vulkaninfo` | bus location | same as the card class |
| Apple Silicon | `system_profiler SPDisplaysDataType` | unified memory | MLX drafter / conductor lane |
| CPU only | `/proc/cpuinfo` | cores, AVX2/AVX512 | drafter (CPU build, low tier) |

Scan output feeds the role picker: 6GB+ VRAM with a supported class = drafter;
below that = verification-only or CPU tier.

## 3. The 80% capacity rule

- **VRAM**: worker budget = 80% of free VRAM at join time (llama.cpp `-mg`,
  vLLM `gpu_memory_utilization=0.80`), re-measured every join.
- **CPU**: at most 80% of cores, niceness-adjusted so the owner never feels it.
- **Time**: idle-first — any owner GPU/CPU activity above a 5% threshold for
  30s pauses the worker within 2s and resumes after 60s idle.
- **Bandwidth**: optional cap in the wizard (default off for pilot).
- The 80% number is written into the node's self-reported receipts, and the
  relay rejects nodes that claim more.

## 4. Worker roles (from the scan)

- **Drafter**: runs DFlash2-Qwen3.8-style speculative drafting; the estate's
  relay sends draft requests, the local verifier (owner's model or our
  verifier) checks every token. Bandwidth = tokens, never weights.
- **Verifier**: lossless check of another peer's drafts; max_ulp receipts.
- **Plain lane**: fallback serving for small models.

## 5. Trust and receipts

- Every node gets a signed identity; every session publishes:
  offered / accepted / rejected, verify cost, max_ulp, and the 80% attestation.
- The registry pins model hashes (the torrent registry from the distribution
  spec); workers can only serve pinned hashes.
- A node that fails a verification audit is quarantined for the session, not
  banned forever.

## 6. Payment (phase 2, ledger first)

- Phase 1: everything runs on the ledger; users see tokens served and
  hypothetical earnings.
- Phase 2: per-accepted-token USDC channels, Antseed-style (4% class fee is
  the benchmark), with the estate as the buyer of record in the pilot.

## 7. Pilot acceptance criteria

1. A fresh machine (borrowed, not estate) joins in under 10 minutes.
2. The scan finds and correctly classes every GPU class listed above (test
   matrix: NVIDIA, AMD Vulkan, Intel Arc, eGPU, Apple Silicon).
3. The 80% cap holds under an owner-load test (worker pauses, receipts show
   the gap).
4. Draft requests run over WAN with acceptance recorded; losslessness
   verified (max_ulp 0).
5. The ledger shows the full session with the node's receipts.

## 8. Risks, stated

- WAN acceptance may drop hard vs the LAN 79.7% — that is the pilot's main
  measurement, and a low number kills the drafting tier, not the project.
- Model licenses: only pinned, redistributable models are served.
- Malicious peers: verification is authoritative, so a bad drafter can only
  waste bandwidth, never corrupt output.

## 9. Out of scope for the pilot

NZB/IRC channels, the torrent registry product page, payment rails, and
Windows-native workers (VM route covers Windows).
