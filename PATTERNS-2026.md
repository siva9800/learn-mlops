# MLOps and AI inference patterns, December 2026

Research behind the MLOps curriculum v0.2, done 17 December 2026. For the instructor and note writers. Refresh every six months; the serving and GPU parts age fastest.

**How to read this:** each line says where it came from. **Primary** = the project's own site, docs or release blog. **Secondary** = third-party blogs, where versions and dates often disagree. Before a note states a version or date, check it on the primary source again on the day the note is written.

---

## 1. LLM serving

**The engine layer.** vLLM is the default open-source engine for self-hosted open-weight models (continuous batching, PagedAttention KV cache, prefix caching, OpenAI-compatible API). SGLang is the usual alternative for shared-prefix and agent traffic (RadixAttention). Benchmarks between them vary by workload and source; at 100 concurrency one comparison put vLLM, SGLang and TensorRT-LLM within about 15 percent of each other. *Secondary* ([premai](https://www.premai.io/blog/llm-inference-servers-compared-vllm-vs-tgi-vs-sglang-vs-triton-2026/), [ajayk.sh](https://www.ajayk.sh/blog/llm-inference-engines-vllm-sglang-tensorrt-2026/), [aquanode](https://www.aquanode.io/blog/llm-inference-engines)).

**NVIDIA Dynamo** is a coordination layer on top of the engines, not a replacement: it splits prefill and decode across GPU pools and moves KV cache between them. Useful at multi-node scale, overkill on one node. 1.0 GA reported March 2026. *Secondary* ([spheron](https://www.spheron.network/blog/nvidia-dynamo-disaggregated-inference-guide/)).

**The routing layer: Gateway API Inference Extension (GAIE).** Adds InferencePool and the Endpoint Picker, which routes LLM requests by queue depth, KV cache usage and prefix match, through Envoy ext-proc. *Secondary* ([agentgateway blog](https://agentgateway.dev/blog/2026-03-19-agentgateway-llm-d-gaie-inference-serving/), [iotdigitaltwinplm](https://iotdigitaltwinplm.com/llm-d-kubernetes-distributed-llm-inference-prefill-decode-disaggregation-2026/)). Check the kubernetes-sigs/gateway-api-inference-extension repo for the current version.

**llm-d.** Kubernetes-native distributed inference built on vLLM + GAIE, organised as "well-lit paths": tested recipes (Helm charts, benchmarks, monitoring) for patterns like intelligent routing, prefill/decode disaggregation and wide expert parallelism. Accepted into the CNCF Sandbox, announced 24 March 2026. *Primary* ([CNCF blog](https://www.cncf.io/blog/2026/03/24/welcome-llm-d-to-the-cncf-evolving-kubernetes-into-sota-ai-infrastructure/), [llm-d docs](https://llm-d.ai/docs), [GitHub](https://github.com/llm-d/llm-d)). A v1.0 blog exists ([llm-d.ai](http://llm-d.ai/blog/llm-d-v1.0-state-of-the-art-inference-ready-for-day-2)); release dates in secondary sources conflict, so check the releases page.

**Adoption advice that most sources agree on:** start with cache-aware routing; split prefill and decode only when traffic justifies it. *Secondary* ([Kubezilla](https://kubezilla.io/llm-d-prefill-decode-disaggregation-kubecon-china-2026/), [Qovery](https://www.qovery.com/blog/llm-d-1-0-disaggregated-inference-self-hosting-without-ml-team)). This is why M28 teaches disaggregation as a decision, not a lab.

**KServe.** v0.17 (March 2026) made LLMInferenceService production-ready on top of llm-d (KV-cache-aware routing, prefill/decode disaggregation, multi-GPU parallelism). v0.21 (September 2026) added direct KEDA autoscaling for LLMInferenceService with scale-to-zero, canary traffic splitting on RawDeployment HTTPRoutes and a standalone tokenizer; it also removed a deprecated plugin (breaking for upgrades). *Primary* ([v0.17 blog](https://kserve.github.io/website/blog/kserve-0.17-release), [v0.21 blog](https://kserve.github.io/website/blog/kserve-0.21-release)). v0.20 details only from a secondary source ([classicdba](https://classicdba.com/generative-ai/kserve-020-in-october-2026-what-llminferenceservice-adds-and-what-to-check-before-you-upgrade)).

**KV cache offloading.** LMCache stores KV caches outside GPU memory and shares them across engine instances; integrates with vLLM, SGLang and Dynamo. Its paper reports large throughput gains and finds that context truncation can roughly halve the prefix cache hit ratio. *Primary* ([arXiv paper](https://arxiv.org/abs/2510.09665), [GitHub](https://github.com/lmcache/lmcache), [Dynamo docs](https://docs.nvidia.com/dynamo/zh-CN/v1.0.2/integrations/lm-cache)).

**Not covered by this research:** speculative decoding in production. Check before writing M27.

## 2. Autoscaling and cold start

- Common pattern: KEDA scales vLLM on its waiting-requests metric (`vllm:num_requests_waiting`); Karpenter adds GPU nodes when Pods cannot schedule; DCGM GPU utilisation as a secondary signal. *Secondary* ([scaleops](https://scaleops.com/blog/vllm-kubernetes/), [spheron](https://www.spheron.network/blog/keda-knative-gpu-autoscaling-kubernetes-llm-cold-start/), [kubernetes.recipes](https://kubernetes.recipes/recipes/ai/llm-autoscaling-kubernetes/)).
- Cold start: sources estimate tens of seconds to two minutes for a Pod with cached weights, and around 5-10 minutes when a new GPU node is needed. Requests to a zero-replica Service fail unless something buffers them (KEDA HTTP add-on, Knative, a buffering router). Keep one warm replica for latency-sensitive paths. *Secondary*, rough numbers; students measure their own in M29.
- llm-d's Workload Variant Autoscaler was only mentioned in passing; check llm-d docs.

## 3. GPUs on Kubernetes

**DRA.** Core Dynamic Resource Allocation went GA in Kubernetes v1.34 with a no-breaking-changes promise. Later releases kept graduating parts: v1.36 admin access and prioritised lists; v1.37 extended resource support (a DRA driver can serve `nvidia.com/gpu` requests) and device taints; v1.38 (released 16 December 2026) partitionable devices, consumable capacity and binding conditions. *Primary* ([v1.34 DRA GA](https://kubernetes.io/blog/2025/09/01/kubernetes-v1-34-dra-updates/), [v1.36 DRA](https://kubernetes.io/blog/2026/05/07/kubernetes-v1-36-dra-136-updates/), [v1.37 DRA](https://kubernetes.io/blog/2026/09/03/kubernetes-v1-37-dra-updates/), [v1.38 release](https://kubernetes.io/blog/2026/12/16/kubernetes-v1-38-release/), [DRA docs](https://kubernetes.io/docs/concepts/resource-management/dynamic-resource-allocation/)). Note: the docs page says "stable since v1.35"; the release blog says v1.34. Device plugins are not deprecated (secondary).

**NVIDIA DRA driver** moved to kubernetes-sigs (`dra-driver-nvidia-gpu`). *Secondary* ([ecorpit](https://ecorpit.com/kubernetes-dra-ga-gpu-resourceclaims-migration-2026/), [CNCF blog on DRA](https://www.cncf.io/blog/2026/07/01/understanding-dynamic-resource-allocation-in-kubernetes/)).

**EKS specifics.** *Primary* ([AWS: Auto Mode and Karpenter for AI/ML](https://docs.aws.amazon.com/eks/latest/userguide/ml-node-pools.html), [AWS: NVIDIA DRA driver or device plugin](https://docs.aws.amazon.com/eks/latest/userguide/device-management-nvidia-dra-device-plugin.html), [AWS: GPU NodePool with Terraform](https://docs.aws.amazon.com/eks/latest/userguide/ml-inference-gpu-nodepool-tf.html), [EKS best practices: AI/ML compute](https://docs.aws.amazon.com/eks/latest/best-practices/aiml-compute.html)):
- EKS Auto Mode uses a Bottlerocket accelerated AMI with the NVIDIA driver, device plugin and SOCI parallel image pull built in.
- With self-managed Karpenter you choose Bottlerocket or AL2023; the AL2023 NVIDIA AMI has the driver but not the device plugin.
- DRA for NVIDIA GPUs in Auto Mode and Karpenter was announced 9 November 2026; Auto Mode bundles the NVIDIA DRA driver on Kubernetes 1.36+, Karpenter users install it ([AWS builder post](https://builder.aws.com/content/3N6fJe2y93jhmE4UUrMHUsTdVkT/amazon-eks-auto-mode-and-karpenter-support-for-dra)).
- At the time of writing Auto Mode did not support the g7 family (driver version gap). Check the EKS docs before choosing instance types.

**Kueue and training.** Kueue queues and applies quotas to Jobs, JobSets, RayJobs (KubeRay) and Kubeflow TrainJobs; Kueue marks the old v1 PyTorchJob-style integrations deprecated in favour of TrainJob. Kubeflow Trainer v2.4.0 (November 2026) added workload-aware scheduling and DRA. *Primary* ([Kueue repo](https://github.com/kubernetes-sigs/kueue), [Kueue TrainJob docs](https://kueue.sigs.k8s.io/docs/tasks/run/trainjobs/), [Kubeflow Trainer releases](https://github.com/kubeflow/trainer/releases)).

**CNCF Kubernetes AI Conformance.** Launched November 2025; 31 certified platforms by March 2026; self-assessed, with automated tests and agentic workload checks on the roadmap. Useful as an "AI-ready cluster" checklist (M36). *Primary* ([launch](https://www.cncf.io/announcements/2025/11/11/cncf-launches-certified-kubernetes-ai-conformance-program-to-standardize-ai-workloads-on-kubernetes/), [March 2026 update](https://www.cncf.io/announcements/2026/03/24/cncf-nearly-doubles-certified-kubernetes-ai-platforms/), [requirements repo](https://github.com/cncf/k8s-ai-conformance)).

## 4. Model weights as OCI artifacts

OCI image volumes (mount an OCI image read-only as a Pod volume, KEP-4639) reported stable in Kubernetes v1.36. Pattern: the server image stays fixed and the weights ship as a separate, pinned OCI artifact. KServe supports it through an `oci+native://` storage URI. Adding warm replicas becomes independent of model size; cold pulls can be slower than a plain download. *Secondary* ([srekubecraft](https://srekubecraft.io/posts/kubernetes-image-volumes-model-weights/), [ecorpit](https://ecorpit.com/kubernetes-oci-image-volumes-model-weights-2026/), [matthewswong](https://www.matthewswong.com/en/blog/oci-model-artifacts-kserve-faster-model-cold-start/)). Confirm the stable version in the Kubernetes docs before writing M15.

## 5. LLMOps: tracking, prompts, evals, tracing

**MLflow 3** covers GenAI as well as classical ML: OpenTelemetry-based tracing, a prompt registry (`mlflow.genai.register_prompt`, `{{variable}}` templates), and evaluation through `mlflow.genai.evaluate` with scorers and built-in LLM judges. Minor releases roughly monthly. *Primary* ([MLflow 3 docs](https://mlflow.org/docs/latest/genai/mlflow-3/), [releases](https://mlflow.org/releases/3/)). Langfuse is the main open-source alternative ([comparison](https://dev.to/shubhampalriwala/mlflow-3-vs-langfuse-for-llm-tracing-evals-and-prompt-management-2026-4eh0)). We use MLflow for both course features to keep one tool.

**OpenTelemetry GenAI semantic conventions** are still "Development", not stable. In June 2026 (semconv v1.42.0) they moved to a separate repo, open-telemetry/semantic-conventions-genai. Recent additions cover agent and tool spans. *Primary* ([GenAI spans spec](https://opentelemetry.io/docs/specs/semconv/gen-ai/gen-ai-spans/), [new repo](https://github.com/open-telemetry/semantic-conventions-genai)). Tell students attribute names can still change.

**Patterns most 2026 guides agree on** (*secondary*, [futureagi](https://futureagi.com/blog/mlops-vs-llmops-2026/), [ajayk.sh](https://www.ajayk.sh/blog/what-is-mlops-vs-llmops-vs-agentops-2026/), [Data Phoenix](https://dataphoenix.info/articles/10-mlops-technologies-and-trends-to-watch-in-2026)):
- A regression eval suite gates every LLM release in CI
- Drift triggers retraining instead of a calendar
- LLM "drift" is watched through eval scores on live traffic, not input feature statistics
- AgentOps adds tool definitions and permission policies to what is versioned and evaluated

## 6. AI gateways and MCP

**Gateways.** Three open-source options keep coming up: the Envoy-based AI gateway (secondary sources report it was renamed "Agent Router" in September 2026 and joined the Agentic AI Foundation; confirm on the project site), agentgateway, and LiteLLM. Common features: provider routing, virtual keys, token-based rate limits, budgets, MCP gateway. *Secondary* except agentgateway docs ([agentgateway rate limits](https://agentgateway.dev/docs/standalone/latest/documentation/configuration/resiliency/rate-limits/), [TrueFoundry review](https://www.truefoundry.com/blog/envoy-ai-gateway-review), [DigitalAPI roundup](https://www.digitalapi.ai/blogs/best-ai-gateways)).
- Token limits only know usage after a streamed response ends, so an admitted stream can overshoot; pair them with `max_tokens` and request size limits.
- MCP calls are rate limited by request count, often per client and per tool.
- Internet-facing gateways with weak or no authentication were reported in 2026; check the chosen gateway's security advisories before the lab.

**MCP.** Latest specification revision 2026-07-28, now under the Agentic AI Foundation (Linux Foundation): stateless core (no session handshake), authorization changes against OAuth mix-up attacks, a feature deprecation policy. Next revisions targeted for 2027. *Primary* ([MCP blog](https://blog.modelcontextprotocol.io/posts/2026-07-28/), [AAIF migration post](https://aaif.io/blog/mcp-2026-07-28-whats-changing-and-how-to-migrate)), plus press ([The Register](https://theregister.com/ai-and-ml/2026/07/29/mcp-gets-an-enterprise-makeover/5280027)).

## 7. Pipelines and features (classical MLOps)

- Argo Workflows: Kubernetes-native, every step a container; Kubeflow Pipelines compiles to Argo Workflows underneath. Airflow suits teams that already run it; Metaflow and Prefect are data-scientist-friendly. Secondary sources say Airflow 2 reached end of life in April 2026; verify. *Secondary* ([devopsboys](https://devopsboys.com/blog/argo-workflows-vs-prefect-vs-airflow-ml-pipelines-2026), [zenml](https://www.zenml.io/blog/metaflow-vs-kubeflow)).
- Feast remains the most cited open-source feature store; it needs separate jobs to compute features. Its 2026 release status was not confirmed. ([Feast blog](https://feast.dev/blog/feast-mlflow-kubeflow/)).

## 8. Version snapshot, 27 December 2026

Latest stable release of each tool on 27 December 2026, read from each project's GitHub releases page (`gh api repos/<owner>/<repo>/releases`, pre-releases skipped). This is a snapshot for planning, not a pin: notes still check again on the day they are written.

| Tool | Latest stable | Released | Used in |
|---|---|---|---|
| Kubernetes | v1.38.0 | 2026-12-16 | whole course |
| vLLM | v0.36.0 | 2026-12-25 | M27-M29 |
| KServe | v0.21.0 | 2026-09-25 | M16, M17, M28 |
| Gateway API Inference Extension | v1.6.2 | 2026-09-17 | M28 |
| llm-d | v1.1.0 | 2026-12-07 | M28 |
| NVIDIA Dynamo | v1.8.0 | 2026-12-18 | M28 (concept) |
| LMCache | v0.5.9 | 2026-12-02 | M28 (concept) |
| NVIDIA DRA driver (`dra-driver-nvidia-gpu`) | v0.5.1 | 2026-10-12 | M26 |
| Kueue | v0.21.2 | 2026-12-17 | M10, M36 |
| Kubeflow Trainer | v2.4.0 | 2026-11-06 | M10 (by name) |
| MLflow | v3.19.0 | 2026-12-21 | M07-M09, M31, M32 |
| Argo Workflows | v4.1.8 | 2026-12-18 | M11, M12 |
| KEDA | v2.21.2 | 2026-12-16 | M29 |
| DVC | 3.68.0 | 2026-12-25 | M05 |
| Feast | v0.69.0 | 2026-12-04 | M06 (when not to use it) |

Not checked: EKS-supported Kubernetes versions (`aws eks describe-cluster-versions` needs valid AWS credentials; none were available). Check before writing the EKS days.

## 9. Open checks before writing notes

- EKS-supported Kubernetes versions (with `aws eks describe-cluster-versions`), and recheck the table above
- Which AI gateway to standardise on, and its current name
- GPU instance types available to Auto Mode vs Karpenter in the course region, and their prices
- Speculative decoding: worth a section in M27 or not
