# MLOps Engineering: run TE Kart's models in production

This is the curriculum for the MLOps course. It sits on top of the [DevOps Core](https://github.com/siva9800/learn-devops/blob/devops-core/CURRICULUM.md) the same way the SRE and AI Era tracks do.

**Version:** v0.2 draft, 17 December 2026; tool versions rechecked 27 December 2026. v0.2 follows the serving, GPU and LLMOps patterns current in December 2026 (see [PATTERNS-2026.md](PATTERNS-2026.md) for the research, sources and a version snapshot). Replaces the earlier 16-lesson design (see section 8).

**What this course is:** you already know how to run TE Kart on EKS with Terraform, Helm, CI/CD and Argo CD. Now TE Kart gets two machine learning features, and you are the engineer who has to train them repeatably, ship them safely, put them on GPUs, keep the bill under control, notice when they go wrong, and stop an AI assistant from doing damage.

**What it is not:** it is not a data science course. We train only small, simple models, and only so you understand what you are operating. How models work in depth is a separate machine learning course (optional). It is also not AIOps (using AI to run operations); that is in the AI Era course's AI track.

**Length:** 41 days, M01-M41. One 90-minute live session per day plus self-practice.

```mermaid
flowchart LR
    CORE["DevOps Core<br/>C01-C65<br/>(or prior DevOps experience)"] --> PY["Python block<br/>5 days, shared with AI Era<br/>(skip if you know Python)"]
    PY --> M["MLOps track<br/>M01-M41"]
    M --> J["MLOps, ML platform and<br/>AI infrastructure roles"]
```

---

## 1. Who it is for and how the course is put together

**Two ways in, one track:**

| Batch | Days | Who |
|---|---|---|
| **Full course** | DevOps Core C01-C65 + Python block (Slot A, after C18) + MLOps track (Slot B, after C65) = **111 days** | Freshers and career switchers |
| **MLOps track only** | Python block (if needed) + M01-M41 = **41-46 days** | DevOps Core graduates and working DevOps, cloud and platform engineers |

The MLOps track is written once and is the same in both. It follows the core plug rules: it adds days, it never edits core days.

**Entry check for the track-only batch.** A student must be able to do these core days without help, because the track builds directly on them:

| Need | Core days |
|---|---|
| Docker images and Compose | C38-C42 |
| Kubernetes workloads, probes, scheduling, autoscaling, Gateway API with Envoy Gateway, Helm | C43-C52 |
| EKS, Pod Identity, Karpenter | C53-C55 |
| Terraform modules and remote state | C32-C37 |
| GitHub Actions with OIDC to AWS | C56-C60 |
| Argo CD | C61-C62 |
| Python: functions, packages, virtual environments, reading other people's code | Python block (AI Era Days 18-22) |

---

## 2. Design principles

These are the DevOps Core principles, plus four of our own.

- **One app, one story.** TE Kart again. Students do not meet a new toy app; the store they already run gets ML features.
- **Manual first, then automate.** Train by hand, then as a script, then as a Job, then as a pipeline, then gated in CI.
- **Same day shape every day.** Notes, quiz, lab, assignment (the website day-page format). Every lab step has a `check:` command.
- **Break it on purpose.** Every module ends with injected failures and a written root-cause analysis.
- **Prove it.** Every day says how a student proves the result with real output.
- **Numbers, not adjectives** (MLOps addition). "The model is good" is not allowed. Every model claim comes with a metric against a baseline; every serving claim comes with a latency percentile; every GPU claim comes with a cost.
- **Verify the AI** (MLOps addition). LLM outputs, LLM judges and AI-written code are checked like any other untrusted input.
- **Cost ceiling** (MLOps addition). GPU labs state the instance, the expected time, and the teardown. Scale-to-zero is the default. If a student has no GPU quota, every GPU lab has a CPU fallback with a small model (slower numbers, same lesson).
- **Simple first, advanced only when the numbers ask for it** (MLOps addition). One vLLM replica before smart routing; smart routing before splitting prefill and decode. Students learn when the advanced pattern pays for itself, not just how to install it.
- **Versions and prices are checked when the notes are written**, against official sources, and are not fixed in this plan. The serving and GPU modules are reviewed every six months against PATTERNS-2026.md and its successors.

---

## 3. The app: two ML features for TE Kart

**TE Kart Forecast (classical ML).** Predicts how many units of each product will sell in the next 7 days, so the operations dashboard can say "reorder soon". Trained on TE Kart's own order history. It is tabular, small, runs on CPU, and is a nightly batch job, which is how most real ML in companies runs. Its natural failure: a festival sale week arrives, demand jumps, and the model keeps predicting a normal week. That is drift, and students will cause it and catch it.

**Ask TE Kart (LLM).** A shopping assistant on the storefront. It answers product questions from the catalogue (RAG over TE Kart's products, stored with pgvector in the PostgreSQL TE Kart already has) and checks order status and stock through tools (an agent). It runs on a hosted model first, then on an open model served by vLLM on a GPU pool, with the hosted model as fallback. Its natural failures: slow answers, wrong answers, a cost spike, and a product review that contains a prompt injection.

One tool keeps both features together: **MLflow** tracks the forecast's experiments and models, and also the assistant's prompts, traces and evaluations.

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

**What has to be built in TE Kart before the first class** (none of this exists yet):
- A synthetic order history generator with weekly patterns and festival spikes (the forecast needs months of data)
- A `predictions` table and a "reorder soon" panel on the operations dashboard
- The Ask TE Kart chat widget and API, and pgvector in TE Kart's PostgreSQL
- Course Terraform: S3 + RDS for MLflow, a GPU Karpenter NodePool

---

## 4. Course roadmap

| Module | Days | Topic |
|---|---|---|
| 1 | M01-M06 (6) | MLOps foundations for operators |
| 2 | M07-M12 (6) | Experiments, registry and training pipelines |
| 3 | M13-M19 (7) | Serving and CI/CD for models |
| 4 | M20-M22 (3) | Monitoring models and drift |
| 5 | M23-M32 (10) | LLMs, GPUs and inference at scale |
| 6 | M33-M37 (5) | Operating AI safely in production |
| 7 | M38-M41 (4) | Final project and defence |

```mermaid
flowchart LR
    M1["1 Foundations<br/>M01-M06"] --> M2["2 Pipelines<br/>M07-M12"] --> M3["3 Serving + CI/CD<br/>M13-M19"] --> M4["4 Monitoring<br/>M20-M22"]
    M4 --> M5["5 LLMs + GPUs<br/>M23-M32"] --> M6["6 Safe AI ops<br/>M33-M37"] --> M7["7 Project<br/>M38-M41"]
```

Modules 1-4 are classical MLOps on TE Kart Forecast. Modules 5-6 are LLMOps on Ask TE Kart. Module 7 runs both.

**The inference stack students build in Module 5**, one layer per day, each added only after the layer below is measured:

```mermaid
flowchart TB
    U["Storefront: Ask TE Kart"] --> GW["AI gateway<br/>keys, token budgets, fallback (M24)"]
    GW --> R["Inference-aware routing<br/>Gateway API Inference Extension (M28)"]
    R --> S["Model servers<br/>vLLM via KServe (M27-M28)"]
    S --> G["GPU nodes<br/>Karpenter, device plugin, then DRA (M25-M26)"]
    A["Autoscaling on queue depth<br/>KEDA, scale to zero (M29)"] -.-> S
    W["Model weights<br/>OCI image volume (M27)"] -.-> S
```

---

## 5. Day by day

### Module 1: MLOps foundations for operators (M01-M06)

#### M01 What MLOps Is, and Why Models Break Differently
- Three things change in an ML system, not one: code, data and the model
- The ML lifecycle loop: data, train, evaluate, deploy, monitor, retrain
- What breaks in ML that never breaks in a web app: silent wrong answers, changing data, training-serving skew, accuracy you only learn a week later
- Who does what: data scientist, ML engineer, MLOps and platform engineer; MLOps vs LLMOps vs AgentOps vs AIOps
- Meet TE Kart Forecast and Ask TE Kart
- **Lab:** on the TE Kart architecture, mark where each model sits, what data it reads, what it writes, and who is paged when it is wrong
- **Prove it:** the map, plus one failure per model that a normal web-service health check would never catch

#### M02 Just Enough ML I: Train a Model Yourself
- Features, labels, training vs inference; train, validation and test data
- Baseline first: "same as last week" is a forecast, and the model has to beat it
- Overfitting in one picture
- What a model file really is: pickle and joblib, ONNX, safetensors
- **Lab:** export TE Kart order history to CSV; train a stock forecast with scikit-learn; save it; load it in a fresh process and predict
- **Prove it:** MAE for the model and for the naive baseline on held-out weeks; the model wins

#### M03 Just Enough ML II: Read an Evaluation Honestly
- Metrics an operator meets: MAE and MAPE for forecasts; precision, recall and the confusion matrix for classifiers; why one number hides things
- Data leakage, and why time series must be split by time
- The questions to ask when a data scientist hands you a model and a score
- Embeddings and LLMs in operator terms: vectors, tokens, context (groundwork for Module 5)
- **Lab:** a notebook claims 98 percent; find the leak (it trains on the future), fix the split, see the honest score
- **Prove it:** before and after metrics, and one sentence naming the leak

#### M04 From Notebook to Reproducible Training
- The handoff: notebook to `train.py`; config files, random seeds, pinned dependencies with a lockfile
- Reproducible means same data + same code + same config gives the same model
- Training code as a container image
- **Lab:** turn the M02 notebook into a configurable `train.py`; containerise it; run it twice and compare
- **Prove it:** two runs with identical metrics; a third with a changed seed, and the difference explained

#### M05 Data Versioning and Validation
- Where training data comes from: TE Kart orders in PostgreSQL, extracted nightly to S3
- DVC with an S3 remote: data versions tied to Git commits
- Schema and data validation that fails fast (tool chosen when the notes are written)
- Lineage: which data made which model
- **Lab:** version two order snapshots with DVC; add validation; feed it a broken extract (negative quantities, missing dates) and watch it stop
- **Prove it:** both data versions listed; the validation error naming the bad column

#### M06 Features and Training-Serving Skew
- Features as code: lags, rolling averages, festival flags
- Offline vs online features; training-serving skew, the most common silent ML bug
- Feature stores (Feast) and when you do not need one (TE Kart does not, and students say why)
- **Lab:** one feature module shared by training and serving; change a feature on the serving side only; catch it with a skew test
- **Prove it:** the failing skew test, then green after the fix

### Module 2: Experiments, registry and training pipelines (M07-M12)

#### M07 Experiment Tracking with MLflow
- Runs, parameters, metrics, artifacts; autologging; comparing runs
- Why "which settings made the model in production" must be one query
- MLflow today covers classical models and LLM apps (prompts, traces, evaluations); we use the classical half now and the LLM half in Module 5
- **Lab:** track five forecast experiments locally; choose the best by validation MAE, not by eye
- **Prove it:** the comparison view and the chosen run id

#### M08 MLflow on EKS
- Tracking server architecture: backend store on RDS PostgreSQL, artifacts on S3, access control
- Install with Helm; S3 access through Pod Identity, no keys
- **Lab:** Terraform the RDS database and S3 bucket; install MLflow on the course cluster; log a run from your laptop and from a Pod
- **Prove it:** the run in the UI; the artifact in S3; no AWS keys anywhere in the Pod

#### M09 The Model Registry and Promotion
- Registered models, versions, aliases (champion, challenger), tags, signatures
- Promotion rules: what is allowed to move the champion alias
- **Lab:** register two forecast versions; a promotion script that refuses a challenger that is not better; one query from champion to run to data version
- **Prove it:** the query output showing the full chain

#### M10 Training Jobs on Kubernetes and Kueue
- Training as a Kubernetes Job: requests and limits, retries, deadlines, scratch storage
- Spot capacity for training through Karpenter; checkpoints so an interruption does not lose the work
- Kueue: queues and quotas, so one team's training jobs wait in line instead of starving everyone else; it also queues RayJobs and Kubeflow TrainJobs, which students meet only by name here
- **Lab:** run `train.py` as a Job on EKS that reads DVC data from S3 and logs to MLflow; put it behind a Kueue queue with a small quota and submit three; terminate a node mid-run
- **Prove it:** jobs admitted one by one by Kueue; the Job events showing the restart; a completed run in MLflow

#### M11 Training Pipelines with Argo Workflows
- Why a pipeline: extract, validate, features, train, evaluate, register
- Argo Workflows: templates, DAGs, artifacts, retries, caching
- How the others compare: Kubeflow Pipelines (runs on Argo Workflows underneath), Airflow, Metaflow, Prefect, SageMaker Pipelines; when teams pick each
- **Lab:** the forecast pipeline as an Argo Workflow; make validation fail and see the later steps not run
- **Prove it:** the workflow graph for a green run and for the run stopped at validation

#### M12 Scheduled Retraining and Pipelines Capstone Lab
- CronWorkflows; event triggers when a new extract lands in S3 (Argo Events)
- Retraining registers a challenger only; it never replaces the champion by itself
- What one training run costs
- **Lab:** injected failures: a bad extract, a training Pod OOMKilled, S3 access denied, a job stuck in the Kueue queue
- **Prove it:** a root-cause analysis for each failure with the line of evidence that found it

### Module 3: Serving and CI/CD for models (M13-M19)

#### M13 Serving Patterns: Batch and Online
- Batch, online and streaming inference; freshness vs latency vs cost
- Most company ML is batch, and the forecast is too
- **Lab:** a nightly CronJob writes predictions to PostgreSQL with the model version; the dashboard shows "reorder soon"
- **Prove it:** prediction rows carrying the model version; the panel showing them

#### M14 An Online Inference API
- A FastAPI prediction service: input validation, loading the model at startup, warm-up, `/ready` only after the model loads
- CPU inference and concurrency: workers, Python's GIL, why async does not make model maths faster
- Metrics: latency histogram, predictions per model version
- **Lab:** a "what-if" forecast endpoint; load test with k6; find the worker count that meets the latency target
- **Prove it:** p95 latency before and after tuning; `/ready` returning 503 until the model is loaded

#### M15 Packaging Models for Serving
- Three ways to get a model into a Pod: baked into the image, downloaded from the registry at start, or published as an OCI artifact and mounted as a read-only **image volume** (stable in Kubernetes since v1.36)
- Trade-offs: image size, cold start, rollback, who can change the model without rebuilding the server
- Pickle can run code on load; ONNX for portable and fast CPU inference; safetensors for weights
- **Lab:** ship the forecast all three ways; convert to ONNX; compare
- **Prove it:** a table of image size, cold start and latency for each; ONNX outputs equal to the original within tolerance; a model upgrade done by changing only the image volume tag

#### M16 KServe on EKS
- InferenceService, predictors, storage URIs (S3 and OCI); raw deployment vs serverless mode
- Autoscaling models, and what scale-to-zero costs you in cold start
- **Lab:** serve the champion forecast from its MLflow artifact through KServe; scale it under load
- **Prove it:** InferenceService Ready; a prediction with `curl`; replicas rising and falling

#### M17 Safe Model Rollouts
- Canary, shadow and A/B for models; why a model rollout needs a business metric, not only error rates
- Traffic splitting in KServe or with Argo Rollouts
- **Lab:** challenger at 10 percent; a third version in shadow; compare predictions; roll back
- **Prove it:** request counts per version; the rollback in one command

#### M18 Testing ML Systems
- Tests for ML: data tests, feature tests, model behaviour tests, API contract tests, load tests
- Evaluation gates: against the champion, not a fixed number; minimum improvement; checks per product category
- **Lab:** behaviour tests (festival days must not lower the forecast; stock is never negative) and a gate script
- **Prove it:** the gate passing the champion and failing a deliberately bad model, with the reason printed

#### M19 CI/CD and GitOps for Models
- Two pipelines: code CI builds the image; model CI trains, gates and registers
- GitOps for model versions: a PR bumps the model version in the Helm values, Argo CD deploys it, rollback is a revert
- **Lab:** GitHub Actions with OIDC runs the gate and opens the PR; Argo CD deploys; then a worse model is pushed and blocked
- **Prove it:** the blocked run's log; the merged PR and Argo CD history for the good model

### Module 4: Monitoring models and drift (M20-M22)

#### M20 What to Monitor in an ML Service
- Four layers: infrastructure, service, input data, model output and accuracy (and the business number above them)
- Delayed ground truth: the forecast's real accuracy is known a week later, so watch proxies meanwhile
- Built on the Prometheus and Grafana stack TE Kart already exposes metrics to
- **Lab:** a forecast dashboard: latency, input distributions, prediction distribution, accuracy as actual sales arrive
- **Prove it:** every panel showing real data

#### M21 Drift
- Data drift, concept drift, and plain upstream bugs that look like drift
- Drift statistics in plain words (PSI, KS test); drift reports and metrics into Prometheus
- **Lab:** simulate a festival sale week; get the drift alert; watch forecast error climb
- **Prove it:** the drift report, the fired alert and the error chart

#### M22 Model Incidents and the Monitoring Capstone Lab
- Runbook for a model incident: roll back the model, retrain, or fall back to the baseline rule
- Drift as the retraining trigger instead of a fixed calendar, with a human approval step
- **Lab:** injected failures: an upstream column renamed, a model that stopped updating, a skew bug
- **Prove it:** a root-cause analysis for each failure

### Module 5: LLMs, GPUs and inference at scale (M23-M32)

#### M23 LLMs for Operators
- Tokens, context window, sampling settings; open-weight vs hosted models
- How an LLM request runs: **prefill** (read the whole prompt, compute-heavy) then **decode** (one token at a time, memory-heavy); the KV cache that connects them
- Memory maths: parameters times bytes per parameter, plus the KV cache, which grows with context length and concurrent users
- **Lab:** run a small open model on CPU; count tokens; measure time to first token and tokens per second at short and long prompts
- **Prove it:** your measurements showing long prompts slow the first token; a memory estimate for a larger model checked against the real figure

#### M24 Hosted Models and the AI Gateway
- Calling a hosted model (Amazon Bedrock or a vendor API): keys in Secrets Manager, timeouts, retries with backoff, rate limits, fallback models
- The AI gateway: one endpoint for many models and providers, per-team virtual keys, token budgets, request logs (candidates compared when the notes are written: the Envoy-based AI gateway, agentgateway, LiteLLM)
- Token budgets have a gap: usage is known only after a streamed answer finishes, so pair them with a `max_tokens` cap and request size limits
- The gateway is now a target: it holds every provider key, so it needs authentication like any admin API
- **Lab:** the first Ask TE Kart on a hosted model behind the gateway; per-student budget; trigger a rate limit; add a fallback model
- **Prove it:** gateway logs with tokens and cost per request; a fallback answer served after an injected 429; a request with no key refused

#### M25 GPUs on Kubernetes I: Getting a GPU
- GPUs for operators: VRAM, CUDA, drivers, why GPU images are so large
- EKS GPU nodes: accelerated AMIs (Bottlerocket includes the NVIDIA device plugin; AL2023 needs it installed), EKS Auto Mode vs self-managed Karpenter, a tainted NodePool that starts at zero, GPU service quotas (request them a week ahead)
- The classic interface: the device plugin and `nvidia.com/gpu: 1`
- **Lab:** a Pod requesting `nvidia.com/gpu` brings a GPU node up; `nvidia-smi` inside it; delete the Pod and watch the node go
- **Prove it:** node up and down timestamps; `nvidia-smi` output; zero GPU nodes at the end

#### M26 GPUs on Kubernetes II: DRA, Sharing and Measuring
- **Dynamic Resource Allocation (DRA)**, the new GPU interface (core GA since Kubernetes v1.34): DeviceClass, ResourceClaim and ResourceClaimTemplate; asking for "a GPU with at least 24 GB" instead of "one GPU"; the NVIDIA DRA driver; device plugin vs DRA and when each still makes sense
- Sharing: one Pod per GPU vs time-slicing vs MIG partitions, and which GPUs support MIG
- DCGM exporter into Prometheus: utilisation, memory, power; an idle GPU is the most expensive thing in the account
- **Lab:** request the GPU through a ResourceClaim instead of `nvidia.com/gpu`; time-slice one GPU across two Pods; a utilisation dashboard; an idle-GPU alert
- **Prove it:** the allocated ResourceClaim; two Pods on one GPU; the alert firing on an idle node

#### M27 Serving Open Models with vLLM
- Why vLLM is the default engine: continuous batching, KV cache management (PagedAttention), automatic prefix caching, an OpenAI-compatible API; where SGLang (shared-prefix and agent traffic) and TensorRT-LLM fit
- Quantisation: memory saved vs quality lost, measured, not assumed
- Cold start is mostly weights: download vs cached volume vs OCI image volume (from M15)
- The new units: time to first token, inter-token latency, tokens per second, queue depth, KV cache usage
- **Lab:** an open model on the GPU pool with vLLM, weights from an image volume, behind the same gateway; load test it and the hosted model; repeat with prefix caching on, using Ask TE Kart's long shared system prompt
- **Prove it:** a benchmark table for both models (TTFT p95 and tokens per second at the same concurrency); TTFT before and after prefix caching

#### M28 Inference-Aware Routing with KServe and the Gateway API Inference Extension
- Why round-robin load balancing is wrong for LLMs: requests differ wildly in size, and a replica that already holds a prompt's prefix in its KV cache answers it much faster
- The Gateway API Inference Extension: InferencePool and the Endpoint Picker, which routes on queue depth, KV cache usage and prefix match; it plugs into the Envoy Gateway students already ran in C47
- KServe LLMInferenceService, built on the llm-d project's patterns
- Concepts only, with the numbers that justify them: prefill/decode disaggregation (separate GPU pools for prefill and decode), KV cache offloading to CPU memory (LMCache), wide expert parallelism for mixture-of-experts models, NVIDIA Dynamo; why most teams start with smart routing and split prefill and decode only at multi-node scale
- **Lab:** two vLLM replicas behind an InferencePool; send multi-turn Ask TE Kart conversations through round-robin, then through the Endpoint Picker
- **Prove it:** prefix cache hit rate and TTFT p95 under both routing modes, same traffic

#### M29 Autoscaling LLMs and Cost per Million Tokens
- Scale on what the engine reports: queue depth (waiting requests) first, GPU utilisation second; KEDA on vLLM metrics
- Scale-to-zero honestly: a new Pod on a warm node takes tens of seconds, a new GPU node takes minutes; buffer requests during cold start or keep one warm replica for user-facing paths
- Spot GPUs and interruption handling
- The arithmetic: price per hour divided by tokens per hour; utilisation decides everything; self-hosted vs hosted API break-even
- **Lab:** KEDA scaling vLLM on its queue metric under a load ramp, including from zero; work out your cost per million tokens and the break-even point
- **Prove it:** scaling events with timings for pod and node cold start; a one-page cost sheet with your measured numbers

#### M30 RAG in Production
- The pipeline: chunk, embed, store, retrieve, generate; pgvector in TE Kart's PostgreSQL
- Indexing as a job: re-index when the catalogue changes; the index is versioned with its embedding model
- Retrieval quality: recall@k on a question set
- **Lab:** index the catalogue; Ask TE Kart answers with product citations; change a price and verify the answer changes after re-indexing
- **Prove it:** your recall@k number; the answer before and after the price change

#### M31 Agents as Workloads
- Tool calling: `get_order_status` and `check_stock`, exposed as an MCP server (current MCP specification checked when the notes are written; it moved to a stateless design in 2026)
- Operating agents: timeouts, step limits, tool permissions, cost runaways; the gateway also governs MCP tools (who may call which tool, how often)
- Tracing LLM and tool calls with OpenTelemetry into MLflow; the GenAI semantic conventions are still marked "Development", so attribute names can change
- **Lab:** add the tools as an MCP server behind the gateway; trace a multi-step question; set a step limit that stops a looping agent
- **Prove it:** a trace with every step's tokens and latency; the loop stopped by the limit; a tool call refused by gateway policy

#### M32 Prompts and Evals as Release Gates
- Prompts in the MLflow prompt registry, not in code strings; model + prompt + index + tools = one release
- Eval sets of real questions; deterministic checks first; LLM judges (scorers) second, and checking the judge against your own grading
- **Lab:** a 30-question eval set run with MLflow's evaluation; a gate in GitHub Actions; a "small wording change" that breaks order-status answers gets blocked
- **Prove it:** the blocked run listing failed questions; the judge's agreement with your manual grades

### Module 6: Operating AI safely in production (M33-M37)

#### M33 Monitoring LLM Systems
- Signals: time to first token, errors, tokens and cost per request and per user, quality (feedback, sampled evals), answers not grounded in the catalogue
- LLM drift is watched through eval scores on sampled live traffic, not input feature statistics
- SLOs for an AI service: latency, cost and quality together
- **Lab:** an Ask TE Kart dashboard and SLO; online evaluation on a sample of live traces; a cost alert when one user's session loops
- **Prove it:** the dashboard, the quality trend from sampled evals, and the fired alert

#### M34 Securing AI Systems
- Prompt injection, direct and indirect: a product review telling the assistant to hand out a discount code
- Personal data in prompts, traces and logs; redaction
- Model supply chain: pickle code execution, safetensors, pinned model revisions, signed OCI model artifacts, provenance
- Exposed infrastructure: gateways, MCP servers and model endpoints reachable without authentication
- **Lab:** red-team a classmate's Ask TE Kart; harden your own with input and output checks, tool permissions and least-privilege IAM
- **Prove it:** an attack that worked before and is blocked after, with the log line

#### M35 Guardrails, Governance and Human Checkpoints
- Guardrails: input and output checks, allowed topics, structured outputs
- Human approval for risky actions; an audit log of every tool call
- Model cards; what an operator must know about the EU AI Act and India's DPDP Act (checked when the notes are written)
- **Lab:** a refund tool that waits for human approval; audit records; a model card for each model
- **Prove it:** the approval flow and the audit records for one request

#### M36 The ML Platform and Golden Paths
- What an internal ML platform gives a team on day one: template, pipeline, registry, serving, monitoring
- A golden path template that produces a compliant model service; Kyverno policy rejects anything that skips it
- Sharing GPUs between teams: Kueue quotas, cost showback per team with OpenCost
- An "AI-ready cluster" checklist: the CNCF Kubernetes AI Conformance requirements (current list read when the notes are written)
- **Lab:** a classmate ships a new model through your template; check your cluster against the conformance list
- **Prove it:** their service live; a non-compliant deployment rejected with the policy message; your checklist with evidence per line

#### M37 AI in Production Capstone Lab
- **Lab:** injected failures: a GPU node that never joins, a ResourceClaim that cannot be satisfied, vLLM out of memory on long prompts, a stale RAG index, a prompt injection, a cost spike
- **Prove it:** a root-cause analysis for each failure

### Module 7: Final project (M38-M41)

#### M38-M40 TE Kart's AI Platform, End to End
Two environments, everything from code:
- TE Kart Forecast: pipeline, eval gate, GitOps deploy, drift monitoring with a working alert
- Ask TE Kart: AI gateway with budgets, inference-aware routing, vLLM on a GPU pool that scales to zero, hosted fallback, eval gate in CI, latency, cost and quality SLOs, a stated cost ceiling
- The agent's MCP tools with a documented blast radius
- A teardown that leaves the account empty

#### M41 Defence and Career
- A 45-minute live defence: the instructor injects a failure while the student explains the system
- "What does this cost at 100 times the traffic, and what breaks first? When would you split prefill and decode?"
- A postmortem for the injected failure
- Resume lines, interview questions, and the recording as the portfolio piece
- **Prove it:** a green eval gate, the dashboards, the postmortem, and an empty account after teardown

---

## 6. Costs and accounts

- Modules 1-4 run on the course EKS cluster with CPU nodes, the same cost profile as the core's EKS days.
- Module 5-7 GPU days use a small GPU instance for short, timed sessions. Exact instance types and prices are checked when the notes are written. Every GPU lab ends with a teardown and a check that no GPU node is left.
- M28 needs two GPU replicas at once for the routing comparison; it is the most expensive single lab and is timed tightly.
- GPU quota is often zero on new AWS accounts. Students request it at the start of Module 4. Without quota, the CPU fallback runs a small model so the lab still works.
- Hosted model labs use a capped key through the gateway with a per-student budget.

---

## 7. Repository layout

This repository (learn-mlops) holds the curriculum and the day notes: `dayNN-slug/notes.md` in the website day-page format (frontmatter, Notes, Members, Quiz, Lab, Assignment), one folder per M-day. The Python block days live where the AI Era course keeps them and are linked, not copied. [PATTERNS-2026.md](PATTERNS-2026.md) records the industry research behind the serving and GPU modules and is refreshed every six months.

---

## 8. What changed

**v0.2 (17 December 2026), after checking current patterns:**
- Module 5 grew to 10 days. New M28: inference-aware routing (Gateway API Inference Extension, KServe LLMInferenceService, llm-d patterns), with prefill/decode disaggregation taught as a concept and a decision, not a lab.
- M26 teaches Dynamic Resource Allocation as the GPU interface alongside the device plugin.
- M15 and M27 add model weights as OCI image volumes.
- M10 adds Kueue for training queues and quotas.
- MLflow now covers both features, including prompts, traces and evaluations (M07, M31, M32).
- AI gateway day covers token-budget gaps, gateway security, and MCP tool governance.
- Total 41 days (111 for the full course).

**v0.1 (17 December 2026), from the README design:**
- **App:** snapvault replaced by TE Kart, the one app every course uses.
- **Size:** 16 lessons became 40 daily sessions. Several old lessons were a week of work each (GPUs on Kubernetes, LLM serving, monitoring).
- **Two concrete models** instead of a general "a model": a classical forecast (Modules 1-4) and an LLM assistant (Modules 5-6).
- **Python** moved out of the track into the shared Python block, so it is written once.
- **Removed** the job-market percentages from the README positioning text; they had no source. Put numbers back only with a source.
- **Kept:** operators not data scientists, MLOps not AIOps, infrastructure is the deliverable, the 45-minute defence with an injected failure.
