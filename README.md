# Learn MLOps: Operate AI as Infrastructure

> **A separate course for a separate batch.** This is not a DevOps module and it is not a machine learning course. It is for the engineer who already knows Docker, Kubernetes, Terraform and CI/CD, and now has to make models run in production: serve them, put them on GPUs, pay for them sensibly, monitor them, gate them in a pipeline, and keep an AI agent from doing damage.

This document is the course design. It defines the audience, the positioning, the sixteen lessons, what each one builds, and what a graduate can claim. Lesson notes are authored against it, one day at a time, in the same house style as the DevOps Masterclass.

---

## Positioning, and one decision made on purpose

**MLOps, not AIOps.** They sound alike and are different jobs. MLOps is operating models as infrastructure: serving, accelerators, pipelines, registries, drift, cost. AIOps is using AI to run operations: incident copilots, anomaly detection, agents in ops. In 2026 postings, about 12 percent of DevOps roles require MLOps or LLM infrastructure skills, and they are the highest-paid slice. Almost nobody posts an "AIOps engineer" role; it is a capability inside SRE tooling. So AIOps lives as [Day 7 of the SRE module](../../DevOps/learn-sre/day07-aiops-and-game-day/notes.md), and this course is MLOps and LLMOps.

**Operators, not data scientists.** The [machine learning course](../../machine-learning/) teaches how models work: regression to transformers. It is a separate track and an optional prerequisite here. This course does not teach backpropagation. It teaches what happens after someone else trained the model and handed it to you.

**Infrastructure is the deliverable.** A RAG chatbot is an AI engineer's portfolio piece. In this course the deliverable is the platform it runs on: the serving, the accelerator scheduling, the objective, the cost ceiling, the pipeline. Same project, different thing graded.

```mermaid
flowchart LR
    ML["Machine learning course<br/>how models work<br/>(separate track, optional)"] -.-> M
    D["DevOps Masterclass<br/>Docker, K8s, Terraform, CI/CD<br/>(required)"] --> M["This course<br/>operate models as infrastructure"]
    M --> J["MLOps / AI infrastructure / platform roles<br/>the 12 percent that pays most"]
    style M fill:#844fff,color:#fff
    style J fill:#2e7d32,color:#fff
```

---

## Who this is for

- **Graduates of the DevOps Masterclass** who want the differentiator.
- **Working DevOps, platform and cloud engineers** whose company just said "we need to run this model" and handed it to them.
- **Not** for people who have never used Kubernetes. That is a hard prerequisite, not a suggestion.

## Format

- Live online cohort, 16 lessons over 6 to 8 weeks at 8 to 10 hours a week.
- One system carried through the whole course, extending the snapvault project with a model-serving platform.
- Real cloud cost is unavoidable in the GPU lessons. The course is designed around scale-to-zero and spot capacity so a student's total spend stays under a stated ceiling, and every GPU lab says exactly what to tear down and when.

---

## Course roadmap (16 lessons, 4 parts)

```mermaid
flowchart LR
    P1["Part 1<br/>Foundations<br/>for operators"] --> P2["Part 2<br/>The model<br/>lifecycle"]
    P2 --> P3["Part 3<br/>LLMs and<br/>accelerators"]
    P3 --> P4["Part 4<br/>Production and<br/>governance"]
    style P1 fill:#1565c0,color:#fff
    style P3 fill:#844fff,color:#fff
    style P4 fill:#2e7d32,color:#fff
```

### Part 1 - Foundations for operators

| Day | Topic | What you learn | What you build |
|---|---|---|---|
| Day 1 | **What MLOps Actually Is** | The production ML loop, why models are not just code, what breaks that never breaks in a web app, and the roles around you | A map of the snapvault platform with every place a model could sit |
| Day 2 | **Just Enough ML for Operators** | Model artifacts, inference versus training, batch versus online, embeddings, what drift is and why it is silent, reading an evaluation report without a statistics degree | Run inference on a downloaded model, locally, and read its metadata |
| Day 3 | **Python and FastAPI for Serving** | The Python an operator needs, a serving endpoint, request validation, concurrency, why Python's global interpreter lock matters for inference | A containerised prediction API with health and metrics endpoints |
| Day 4 | **Data and Feature Pipelines** | Data versioning with DVC, feature pipelines, schemas and validation, lineage, the feature store idea and when you do not need one | Versioned training data with a validation gate in CI |

### Part 2 - The model lifecycle

| Day | Topic | What you learn | What you build |
|---|---|---|---|
| Day 5 | **Experiment Tracking and the Model Registry** | MLflow tracking, parameters and artifacts, the registry, stages and promotion, model lineage, why "which model is in prod" must be answerable in one query | MLflow on EKS with a registered model and a promotion rule |
| Day 6 | **Training Pipelines as Workflows** | Argo Workflows, DAGs, retries and caching, scheduled retraining, resource requests for training jobs, cost of a training run | A retraining pipeline that runs on a schedule and registers its output |
| Day 7 | **Packaging and Serving Models** | Serving options from FastAPI to KServe, model loading and warm-up, batching, versioned endpoints, canary and shadow deployment of a model | Two model versions behind one endpoint, with traffic split |
| Day 8 | **CI/CD for Models** | Tests for models, evaluation gates that block a bad model, reproducibility, rollback of a model as easily as an image, GitOps for model versions | A pipeline where a model that scores below threshold cannot ship |

### Part 3 - LLMs and accelerators

| Day | Topic | What you learn | What you build |
|---|---|---|---|
| Day 9 | **GPUs on Kubernetes** | Device plugins, the NVIDIA GPU Operator, node pools, scheduling, sharing with MIG and time-slicing, DCGM metrics into Prometheus, why an idle GPU is the most expensive thing you own | A GPU node pool on EKS that scales from zero and reports utilisation |
| Day 10 | **Serving Large Language Models** | vLLM, continuous batching, KV cache, quantisation trade-offs, the new units: time to first token, tokens per second, queue depth | An open model served by vLLM behind your own API on the GPU pool |
| Day 11 | **Cost per Million Tokens** | The arithmetic of inference cost, right-sizing, autoscaling on queue depth, scale-to-zero, spot capacity and interruption handling, managed versus self-hosted break-even | A cost dashboard and an autoscaler that hits a stated cost ceiling |
| Day 12 | **RAG and Agent Systems in Production** | Operating a vector database, embedding pipelines, prompt versioning, evaluations as release gates, tracing an LLM call, tool-calling agents as workloads | A RAG service on the platform with versioned prompts and an eval gate |
| Day 13 | **Monitoring Models and LLMs** | Data drift and concept drift, data quality monitors, output quality evaluation in production, hallucination signals, latency and cost SLOs for AI services, alerting on them | Drift and quality monitors with an alert on a real degradation you cause |

### Part 4 - Production and governance

| Day | Topic | What you learn | What you build |
|---|---|---|---|
| Day 14 | **Securing AI Systems** | Prompt injection as a supply chain threat, agent containment with least privilege and human checkpoints, model supply chain and provenance, personal data in training and in prompts, the model as an attack surface | A red-team exercise against a classmate's agent, then hardening your own |
| Day 15 | **The ML Platform and Golden Paths** | Internal ML platforms, a template that produces a compliant model service, policy that rejects anything that skips it, multi-tenancy on shared accelerators, showback of cost per team | A service template another student ships through in under an hour |
| Day 16 | **Capstone: A Model-Serving Platform** | Own it end to end and defend it live | See below |

---

## The capstone

Extend snapvault with a model-serving platform, in two environments, everything from code:

- A model served on an accelerator pool that scales to zero, behind your own API
- A stated latency objective and a stated cost per million tokens, with the dashboard that shows both
- A pipeline that cannot ship a model that fails its evaluation gate
- Drift and quality monitoring with a working alert
- An agent in the pipeline with a documented, provable blast radius
- A postmortem from a failure the instructor injects during the defence

The defence is a 45-minute live session. A failure is injected while the student explains the system. Then: what does this cost at a hundred times the traffic, and what breaks first. The recording is the portfolio piece.

---

## What a graduate can claim

- Serve classical and large language models in production on Kubernetes
- Schedule, share and pay for GPUs deliberately, with utilisation and cost on a dashboard
- Build training and retraining pipelines with tracking, a registry and promotion rules
- Gate model releases on evaluation, and roll a model back like an image
- Monitor drift, data quality and output quality, and alert on them
- Operate RAG and agent systems as workloads, with versioned prompts and evaluation gates
- Contain an AI agent with least privilege, human checkpoints and audit trails
- Run an internal ML platform with golden paths and cost showback

That combination is the most in-demand and least crowded skill set of 2026, and it is built entirely on the DevOps skills the student already has.

---

## What dates fastest, and what will not

The serving runtimes, scheduler choices and accelerator sharing strategies in Part 3 have roughly a six-month shelf life on specifics. Rewrite those labs twice a year. The concepts underneath, scheduling a scarce resource, measuring saturation, paying for idle capacity, gating on evaluation, are stable. Day 14 dates fastest of all, because the attacks are new; treat its tooling as disposable and its threat model as durable.

---

## Authoring status

| Part | Status |
|---|---|
| Course design (this document) | Complete |
| Days 1 to 16 notes | To be authored, one per lesson, in the DevOps Masterclass house style |
| Capstone rubric | To be authored alongside Day 16 |

Prerequisite modules are complete: the [DevOps Masterclass](../../DevOps/README.md), and for the optional theory track, the [machine learning course](../../machine-learning/README.md).
