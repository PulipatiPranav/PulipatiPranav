# Pranav Pulipati

**I train language models to debug code. Then I debug the training.**

```text
┌─ trace: pranav.init() ──────────────────────────────────────────────┐
│                                                                     │
│  [obs]  final-year CS @ KMIT Hyderabad · builds things that ship    │
│  [hyp]  the interesting problems live where ML meets production     │
│         constraints — sandboxes, latency, children, GPUs            │
│  [act]  see repos below                                             │
│                                                                     │
│  reward: ~2.5x over baseline and climbing                           │
└─────────────────────────────────────────────────────────────────────┘
```

Everything I build follows the same loop I trained my models on: **Observation → Hypothesis → Action.** Here's mine.

---

## Observation

Three things I've noticed shipping real systems:

1. Most "RL for LLMs" demos die the moment code execution isn't a toy. Mine runs in a hardened Docker sandbox because I replaced the `exec()` call that would've eventually eaten someone's machine.
2. Most "AI for accessibility" projects never meet an actual user. Mine is in a live clinical pilot with real children and therapists.
3. Most class-imbalance problems get solved with a shrug and `class_weight='balanced'`. Sometimes you have to generate the missing data yourself.

---

## Hypothesis → Action

### [AgentDebuggerEnv](https://github.com/PulipatiPranav/AgentDebuggerEnv) — teach an LLM to debug like an engineer, not autocomplete

**Grand Finalist, Meta AI Hackathon 2026** — top 2,000 of 72,000+ developers, judged by Meta, Hugging Face and PyTorch.

An RL environment where LLMs learn to debug code through a structured **Observation–Hypothesis–Action** loop instead of one-shot guessing.

- Fine-tuned **Qwen2.5-Coder-7B with GRPO** to a **~2.5x total-reward improvement in 250 steps**, with near-immediate format compliance on the structured loop
- Built the part nobody wants to build: a **sandboxed execution engine** (FastAPI + Docker) with time/memory limits — deterministic **AST grading** fused with **LLM-as-judge** hypothesis evaluation
- Designed a **3-tier curriculum** to prevent policy collapse, plus a lazy-load runtime that auto-scales batch sizes across A100 / H100 / T4

<sub>Python · PyTorch · HuggingFace TRL · vLLM · FastAPI · Docker · W&B</sub>

---

### [JoyVerse](https://github.com/PulipatiPranav/Joyverse_Pilot) — adaptive literacy platform for children with dyslexia, **in live clinical pilot**

Not a hackathon demo. Piloting at Unique Intelligence Child Development Centre (Hyderabad), demonstrated three times to **NIEPID** (national institute, Govt. of India) and officially to **CDAC**.

- **On-device emotion sensing:** MediaPipe Face Landmarker → 52 blendshape coefficients → 6-class emotion vector, with EMA smoothing + hysteresis to kill classification flicker. **Zero video or landmark data ever leaves the device.**
- Two algorithms written and unit-tested from scratch: an **SM-2 spaced-repetition scheduler** and a **frustration-aware adaptive difficulty engine** — explicitly ordered to protect a struggling child *before* optimizing challenge
- The unglamorous 80%: **~16K LOC**, 55 REST endpoints, 20 Mongoose models, 3-role JWT/RBAC, 12 games across 8 reading-skill domains, Docker + GitHub Actions CI/CD
- Hardened against real attack vectors — including a **custom NoSQL-injection sanitizer** written to patch an Express 5 incompatibility in the standard library

<sub>React 19 · Node/Express 5 · MongoDB · MediaPipe · Docker · GitHub Actions</sub>

---

### [IntellInspect](https://intellispect.vercel.app/) — defect detection when the data refuses to cooperate

Faced a brutal 320-vs-120 class imbalance. Instead of resampling tricks, built a **Stable Diffusion augmentation pipeline** that generated 2,000+ synthetic defect images, then fine-tuned a **Vision Transformer to 90% accuracy** — deployed containerized, with real-time defect heatmap overlays.

<sub>ViT · Stable Diffusion · Flask · React · MongoDB Atlas · Docker</sub>

---

## Also on the record

| | |
|---|---|
| **Eiger Tech** (SDE Intern) | Shipped an NLP patent-search tool end-to-end — cut search cycles **15%** and QC per-search time **25%**. Real users, Agile sprints, no adult supervision required. |
| **IIT Hyderabad, Thrust Tech Expo 2026** | Ranked **8th of 380 teams** — Orbital Guardian, AI space-debris collision prediction (SGP4 propagation, 3D trajectory viz) |
| **INSPIRE Award, Govt. of India** | National grant for an Arduino + GSM/GPS crash-detection device that auto-alerts emergency contacts on impact |

---

## Stack

```text
core        Python · C++ · JavaScript · SQL · Bash
ml / rl     PyTorch · GRPO (TRL) · HuggingFace · vLLM · LLM-as-judge · fine-tuning
            Stable Diffusion · ViT · MediaPipe (on-device) · NLP · CV
systems     FastAPI · Node/Express · MongoDB · Redis · Kafka · distributed queues
ops         Docker · Kubernetes · GitHub Actions CI/CD · AWS · GCP · Linux · W&B
```

---

## Currently

- Going deeper on **RL for agentic systems** — reward design, curriculum learning, and why policies collapse when you look away
- Operationalizing **vLLM** for inference serving
- Open to **AI/ML and SDE internships** where "it works on my machine" isn't the finish line

```text
[status] reachable
[email]  pranavpulipatix@gmail.com
[web]    [linkedin.com/in/pranavpulipati](url)
```
