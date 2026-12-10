### Artium Goltsman

**AI Systems Architect & End-to-End Engineering Problem-Solver** · Israel (Remote Worldwide & Hybrid IL)

[Live Portfolio](https://artium-goltsman.pages.dev/) · [48h Bottleneck Diagnostic](https://artium-goltsman.pages.dev/advisory/) · [AI Automation](https://artium-goltsman.pages.dev/automation/) · [Resume PDF](https://artium-goltsman.pages.dev/artium-goltsman-resume.pdf) · [Book 20m Call](https://cal.com/artium-goltsman/diagnostic) · [LinkedIn](https://www.linkedin.com/in/artium-goltsman-b04b33233/)

I take broken pipelines and blank architectures from low-level GPU and runtime bottlenecks up to unattended production systems. Most AI work stops at fragile demos or prompt wrappers. My focus is deterministic engineering around neural models where memory ceilings, latency, and blast radius hold under real load.

#### Sanitized Code Specimens (MIT · v0.3.0 · CI Verified)

| Repository | Problem Solved | Verified Stack & CI |
| --- | --- | --- |
| [agent-runtime-guard](https://github.com/artiumgoltsman/agent-runtime-guard) | Multi-harness `PreToolUse` & `PreInvocation` runtime guard (Canonical, Claude Code `exit 2` / `hookSpecificOutput`, Antigravity), `.git/commondir` worktree isolation, best-effort static shell guard, MPEG-TS vs TypeScript media sniffing, compaction/turn-25 circuit breaker, and atomic SHA-256 delta contract cache | [![CI](https://github.com/artiumgoltsman/agent-runtime-guard/actions/workflows/ci.yml/badge.svg)](https://github.com/artiumgoltsman/agent-runtime-guard/actions/workflows/ci.yml) Pure Python stdlib, Linux + Windows CI, Ruff + ty |
| [cuda-block-rms-router](https://github.com/artiumgoltsman/cuda-block-rms-router) | `64x64` block-RMS disagreement quality gate (`+1.22 dB PSNR`, fail-closed `NaN`/`Inf` routing with explicit `ValueError` on dual non-finite) and single-stream CUDA allocator pinning (`15.5 GB OOM -> 0 paging`, `torch.no_grad()`, `record_stream` on `a, b, t, v`) | [![CI](https://github.com/artiumgoltsman/cuda-block-rms-router/actions/workflows/ci.yml/badge.svg)](https://github.com/artiumgoltsman/cuda-block-rms-router/actions/workflows/ci.yml) Python 3.11-3.15, Torch CPU + NumPy + stdlib CI, Ruff + ty |

#### Verified Production Track Record (4,400+ Verified Tests)

- **Multimodal ML & CUDA Pipelines.** 20-check fail-closed multimodal QA harness across 4 neural model families (`SigLIP2`, `Grounding DINO`, `RAFT-large fp16`, isolated 8-axis Gemini VLM critic) + hybrid GPU interpolation (`+1.22 dB PSNR`, `15.5 GB OOM -> 0 paging`), Event Log TDR watchdog, and 4K NV12 pipe optimization (`67 -> 213 fps`, 470 isolated tests).
- **High-Concurrency Edge Web & 3D.** Built and shipped [youvsuniverse.com](https://youvsuniverse.com/) solo on Cloudflare Pages and Workers, serving nearly 2M requests across 8 days (`1.05M peak` in a single day, `0` peak 5xx) across 16 global news outlets on `$0 Pages + $5 cap` with zero runtime LLM calls (571 simulator + 71 edge + 98 Playwright tests).
- **Deterministic Multi-Agent Governance.** Cross-repo operating plane across 4 SHA-256-synced repositories (1,023 commits), pure-stdlib runtime hooks, compaction/turn-25 rotation locks, and CI-enforced `lead != critic` separation (61 governance tests).
- **Private Systems & Commercial Delivery.** Independent Systems Practice (2024–Present) including a 3,073-test private flagship Real-Time Event & Execution Platform (`C# 14 / .NET 10 WPF`, `gRPC/Protobuf Named Pipes`, low-latency TCP sockets, `SQLite WAL`, `DuckDB/Parquet`, zero-dep `Node.js WebSocket`, 3 Cloudflare Workers/D1/R2), owned API-native Google Ads REST API v26 automation (`validateOnly=True` preflight + `TABLET OFF` audit catching 23% wasted spend, 133 tests), and commercial AI video & 3D pipeline engineering under strict NDA for a stealth Israeli AI/AR startup (Oct 2026 – Dec 2026).

#### Working Together

Available for remote system builds, fixed-scope 48-hour production diagnostics, fractional architecture, and selective Remote Worldwide or Hybrid IL proof-evaluated senior engineering roles.

- Direct email `arteom12@gmail.com`
- Screened 20m diagnostic call [cal.com/artium-goltsman/diagnostic](https://cal.com/artium-goltsman/diagnostic)
