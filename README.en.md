# AI Production Line

**Heavy generation on local GPUs, lightweight inference in the cloud. Each step is placed where it belongs.**

Image and video generation with ComfyUI in Docker, speech synthesis, rendering,
a delivery layer and an operations dashboard — in one repository.
Images, video and speech never touch an external generation API.
Text generation does use cloud models, because that is where the quality is.

[![CI](https://github.com/RintaroMatsumoto/ai-production-line/actions/workflows/ci.yml/badge.svg)](https://github.com/RintaroMatsumoto/ai-production-line/actions/workflows/ci.yml)
[![Python](https://img.shields.io/badge/python-3.10%2B-blue)](https://www.python.org/)
[![Dependencies](https://img.shields.io/badge/runtime%20deps-none-success)](requirements.txt)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)

[日本語 README](README.md) · [Architecture](docs/01-architecture.md) · [Generation](docs/03-video-pipeline.md) · [Delivery](docs/07-website.md) · [BI](docs/08-bi-dashboard.md) · [Conversation-memory RAG](docs/09-conversation-memory-rag.md) · [Decision layer](docs/10-decision-gate.md) · [Recent research](docs/11-recent-research.md)

## Where each step runs

Neither "everything local" nor "everything in the cloud" — the split follows the workload.

| Step | Runs on | Why |
|---|---|---|
| Image generation | **Local** (ComfyUI / Docker) | Many attempts; per-call pricing makes cost unpredictable |
| Video generation | **Local** | Same, plus inputs stay on the machine |
| LoRA training | **Local** | Models and datasets are too large to move |
| Speech synthesis | **Local** (VOICEVOX) | Low latency, free, works offline |
| Video assembly | **Local** (Remotion) | Asset transfer would dominate |
| Text generation (design, writing) | **Cloud LLM** | 12GB of VRAM cannot reach the quality that decides the output |
| Text generation (bulk preprocessing) | **Cloud LLM (cheap)** | Unit price matters; faster and cheaper than local |
| Local LLM | **Local** (llama.cpp) | Sensitive work, and a fallback if the cloud is unavailable |
| Delivery | Static hosting | No servers to operate |
| Source collection | External sources | Primary material has to be fetched |

The rule is simple: **the steps whose cost scales with attempts stay local.**
Text is low-volume and its quality sets the quality of everything downstream, so it goes to frontier models.

## Stack

| Layer | Technology |
|---|---|
| Image / video generation | **ComfyUI in Docker** (ai-dock base), SDXL, Flux, Wan 2.2, AnimateDiff |
| Consistency | LoRA (kohya_ss), IP-Adapter FaceID, ControlNet, ReActor |
| Post-processing | Real-ESRGAN, RIFE frame interpolation, LivePortrait / SadTalker / Wav2Lip |
| LLM (local) | llama.cpp (125B MoE, 256K context, 12GB VRAM) |
| LLM (cloud) | Gemini, DeepSeek (text and bulk preprocessing) |
| Decision | **Strands Decider v2 E2B** (System One, non-generative) |
| Speech | VOICEVOX (local HTTP) |
| Video assembly | Remotion (React → MP4) |
| Orchestration | Python (standard library only) |
| Delivery | Static SPA + PWA (no server) |
| Observability | Local BI (stdlib + bundled Chart.js) |
| Runtime | Docker with GPU passthrough, Windows 11 |

## Measured numbers

| Metric | Value | Environment |
|---|---|---|
| Image generation | **~4 s / image** | RTX 3080 10GB, SDXL |
| Image generation | ~12 s / image | RTX 3060 12GB, SDXL |
| Video generation | **~5 s / clip** | RTX 3080, Wan 2.2 TI2V 5B, 832×480 |
| Video generation | ~10 s / clip | RTX 3060, same model |
| LoRA training | 2.40 s/it | RTX 3060, SDXL, kohya_ss |
| Local LLM inference | 10.8 t/s @ 256K context | RTX 3060, 125B MoE |
| Reasoning-effort decision | **0.17–0.47 s / call** | RTX 3060, decider E2B, 9.77GB VRAM |
| Video render | 2 machines in parallel | Remotion |
| External APIs for image/video/speech | **0** | all local |

## Four highlights

**1. ComfyUI as a reproducible Docker service.**
One image, two machines. Custom-node dependencies pinned, Triton + SageAttention
for a 20–30% speedup, models and outputs on separate named volumes, and
`--lowvram --force-fp16` to fit 10–12GB of VRAM.

**2. Generation as a line, not a session.**
Four independent CLI stages, no queue, no workers, no state machine.
Progress is file existence. A failed unit is logged and skipped; the line keeps going.
Rerunning resumes at the first unfinished unit.

**3. Generation, delivery and observability in one loop.**
Outputs ship as a static SPA + PWA (no DB, no API), and a one-command local BI
shows per-stage progress, line health, cost and failures.

**4. Decisions go to a small, non-generative model.**
A decision model picks the reasoning effort (low / high / max) from the user's
prompt. Thresholds are asymmetric: downgrading a trivial request can hurt
quality, while upgrading a complex one only costs more. A failed or slow
decision falls back to the default, and explicit selections are never touched.
Measured at 0.17–0.47 s per decision. Details: [docs/10-decision-gate.md](docs/10-decision-gate.md) (Japanese).

## Related project: conversation-memory RAG

Separately from this pipeline, I run a local RAG that indexes development sessions so a new session can resume with prior context.

It fuses three lanes with RRF: SQLite FTS5 (Japanese bigram), multilingual-e5-small (384 dimensions, float16), and a recency lane. Chunks are 700 characters with 100-character overlap, deduplicated with SHA-256, secrets are redacted, and injection is capped at 3,500 characters once per session.

| Metric | Value |
|---|---:|
| Indexed sessions | 254 |
| Chunks | 30,198 |
| Index DB | 259.8 MB |
| Incremental indexing | every 15 minutes |

Details: [docs/09-conversation-memory-rag.md](docs/09-conversation-memory-rag.md) (Japanese).

## Architecture

```mermaid
flowchart TB
  subgraph CLOUD["Cloud LLM (text only)"]
    G["Gemini"]
    DS["DeepSeek"]
  end
  subgraph LOCAL["Local machines (image / video / speech)"]
    subgraph GEN["Generation"]
      C["ComfyUI<br/>Docker + GPU"]
      L["llama.cpp<br/>local LLM"]
      V["VOICEVOX"]
    end
    subgraph LINES["4 stateless lines"]
      A1["collect"] --> A2["pack.json"]
      A2 --> B1["structure"]
      A2 --> C1["script"]
      C1 --> D1["render"]
    end
    R["Remotion<br/>2 machines"]
    S["Static SPA + PWA"]
    BI["Local BI"]
  end
  G --> A1
  DS --> A1
  G --> B1
  DS --> C1
  C --> D1
  L --> A2
  V --> D1
  D1 --> R
  B1 --> S
  A2 --> BI
  B1 --> BI
  D1 --> BI
```

## Quick start

No runtime dependencies.

```bash
python -m src.pipeline.lines --root samples/lessons --line line2 --dry-run
python -m src.pipeline.progress --root samples/lessons

python samples/make_demo_audio.py
python -m src.pipeline.gates.audio_freshness \
  --scenes samples/scenes.example.json --audio-dir samples/audio
python -m src.pipeline.gates.visual_layout samples/layout.example.json

# Requires a running System One decision endpoint
python -m src.llm.decision_gate --endpoint http://127.0.0.1:8001 \
  --state "Review this design critically and propose improvements"

python -m unittest discover -s tests -v
```

## What is not included

A public edition of a private system. Removed: model files and LoRAs, source
material, generated output, credentials, internal hostnames, production prompts
and character definitions. The conversation-memory RAG implementation itself is
not included; only its design and measurements are in `docs/09`.

Included: design decisions, the Docker setup, generalized implementations,
measured numbers, and a failure log.

## License

Code: [MIT](LICENSE). Documentation: CC BY 4.0.

---

**Rintaro Matsumoto** — 22 years in the Japan Ground Self-Defense Force working
on communications infrastructure and combat simulation systems. Currently
building local-first generative media infrastructure.
