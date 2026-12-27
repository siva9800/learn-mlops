# Learn MLOps: run TE Kart's models in production

You already run TE Kart on EKS with Terraform, Helm, CI/CD and Argo CD. In this course TE Kart gets two machine learning features, and you are the engineer who has to train them repeatably, ship them safely, put them on GPUs, keep the bill under control, notice when they go wrong, and stop an AI assistant from doing damage.

This is not a data science course. We train only small, simple models, and only so you understand what you are operating. It is also not AIOps (using AI to run operations); that belongs to the AI Era course.

**Status:** curriculum v0.2 draft (December 2026). Day notes are not written yet. The full day-by-day plan is in [CURRICULUM.md](CURRICULUM.md).

---

## The two features you will operate

| Feature | What it does | Kind of ML | How it fails |
|---|---|---|---|
| **TE Kart Forecast** | Predicts units sold per product for the next 7 days, so the operations dashboard can say "reorder soon" | Classical, tabular, CPU, nightly batch | A festival sale week arrives and the model keeps predicting a normal week (drift) |
| **Ask TE Kart** | A shopping assistant on the storefront: answers product questions from the catalogue and checks order status and stock | LLM with RAG (pgvector) and tools (an agent), hosted model first, then an open model on vLLM on GPUs | Slow answers, wrong answers, a cost spike, a product review carrying a prompt injection |

MLflow tracks both: the forecast's experiments and models, and the assistant's prompts, traces and evaluations.

```mermaid
flowchart LR
    DB[("TE Kart PostgreSQL<br/>orders, products, pgvector")] --> EX["Nightly extract<br/>to S3 (DVC)"]
    EX --> PIPE["Training pipeline<br/>Argo Workflows"]
    PIPE --> REG["MLflow<br/>models, prompts, traces"]
    REG --> GATE{"Eval gate<br/>in CI"}
    GATE -->|pass| GITOPS["GitOps PR<br/>Argo CD"]
    GITOPS --> BATCH["Forecast<br/>batch + KServe"]
    GITOPS --> LLM["Ask TE Kart<br/>AI gateway, inference routing,<br/>vLLM on GPU"]
    BATCH --> MON["Monitoring<br/>drift, quality, cost"]
    LLM --> MON
    MON -->|drift| PIPE
```

---

## Who it is for

| Way in | Days | Who |
|---|---|---|
| **Full course** | [DevOps Core](https://github.com/siva9800/learn-devops/blob/devops-core/CURRICULUM.md) C01-C65 + Python block (5 days) + MLOps track M01-M41 = **111 days** | Freshers and career switchers |
| **MLOps track only** | Python block (if needed) + M01-M41 = **41-46 days** | DevOps Core graduates and working DevOps, cloud and platform engineers |

For the track-only batch, you should already be able to do these without help: Docker images and Compose, Kubernetes workloads and autoscaling, Helm, Gateway API, EKS with Pod Identity and Karpenter, Terraform modules, GitHub Actions with OIDC to AWS, and Argo CD. [CURRICULUM.md](CURRICULUM.md) section 1 maps each one to the DevOps Core days that teach it.

---

## The course, module by module

| Module | Days | Topic | You finish with |
|---|---|---|---|
| 1 | M01-M06 | MLOps foundations for operators | A forecast you trained yourself, reproducible, on versioned and validated data |
| 2 | M07-M12 | Experiments, registry and training pipelines | MLflow on EKS, a model registry with promotion rules, a scheduled Argo Workflows pipeline behind Kueue |
| 3 | M13-M19 | Serving and CI/CD for models | Batch and online serving, KServe, canary and shadow rollouts, an eval gate that blocks a worse model, GitOps deploys |
| 4 | M20-M22 | Monitoring models and drift | Dashboards, a drift alert you trigger with a festival week, a model incident runbook |
| 5 | M23-M32 | LLMs, GPUs and inference at scale | An AI gateway, GPU nodes that scale from zero, DRA, vLLM, inference-aware routing, KEDA autoscaling, a cost per million tokens you measured, RAG, MCP tools, eval gates for prompts |
| 6 | M33-M37 | Operating AI safely in production | LLM monitoring and SLOs, red-teaming and hardening, human approval for risky actions, a golden path with policy |
| 7 | M38-M41 | Final project and defence | TE Kart's AI platform in two environments, defended live while a failure is injected |

Modules 1-4 are classical MLOps on TE Kart Forecast. Modules 5-6 are LLMOps on Ask TE Kart. Module 7 runs both.

---

## How every day works

- Notes, quiz, lab and assignment, with a `check:` command for every lab step.
- **Prove it:** every day ends with real output that shows the result.
- **Numbers, not adjectives:** a model claim comes with a metric against a baseline, a serving claim with a latency percentile, a GPU claim with a cost.
- **Break it on purpose:** every module ends with injected failures and a written root-cause analysis.
- **Cost ceiling:** every GPU lab states the instance, the expected time and the teardown. Scale-to-zero is the default. Without GPU quota, each GPU lab has a CPU fallback with a small model.

---

## What is in this repository

| File | What it is |
|---|---|
| [CURRICULUM.md](CURRICULUM.md) | The day-by-day plan, M01-M41, with labs and "prove it" checks for every day |
| [PATTERNS-2026.md](PATTERNS-2026.md) | The industry research behind the serving and GPU modules, with sources marked primary or secondary, and a dated tool version snapshot. Refreshed every six months |
| `dayNN-slug/notes.md` | Day notes, added one day at a time (none yet) |

Versions and prices are checked on the day each note is written, against official sources. They are not fixed in the curriculum.
