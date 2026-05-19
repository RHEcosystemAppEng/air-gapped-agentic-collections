# Models Guide

This directory contains deployment manifests and documentation for each LLM model validated in air-gapped environments with the [Red Hat Agentic Packs](https://github.com/RHEcosystemAppEng/agentic-collections). Each model has been tested end-to-end — from weight download to skill execution — on Red Hat OpenShift AI using vLLM with tool calling enabled.

## Model Manifest Structure

Each model directory contains everything needed to deploy and configure the model:

```
<model-name>/
├── servingruntime.yaml           # vLLM ServingRuntime (engine config, GPU allocation, tool calling flags)
├── inferenceservice.yaml         # InferenceService in RawDeployment mode (model path, runtime reference)
├── route-inferenceservice.yaml   # OpenShift Route for external access (edge TLS termination)
├── opencode.json.example         # OpenCode configuration template (copy as opencode.json, set your route URL)
└── README.md                     # Model-specific docs: specs, deployment steps, performance data
```

Some models also include a `troubleshooting.md` with solutions for known issues encountered during deployment.

## Prerequisites

Before deploying any model:

1. **Platform Setup Complete**: GPU Operator and RHOAI installed (see [main README](../README.md))
2. **Namespace Created**: `llm-models` namespace exists
3. **Storage Ready**: PVC `models-storage` exists in `llm-models` namespace
4. **Model Pre-downloaded**: Model files exist in PVC at expected path

## Model Selection Guide

| Model | Parameters | Architecture | GPUs | VRAM | Tokens/sec | Best For | Guide |
|-------|-----------|--------------|------|------|------------|----------|-------|
| **Qwen 2.5 7B** | 7B | Dense | 1 | ~14 GB | ~85-130 | Code generation, multilingual, low VRAM | [Deploy](qwen-2.5-7b-instruct/README.md) |
| **Mixtral 8x7B** | 47B (13B active) | MoE | 1 | ~47 GB | ~62-90 | Balanced quality/speed, strong reasoning | [Deploy](mixtral-8x7b-instruct/README.md) |
| **Mixtral 8x22B** | 141B (39B active) | MoE | 4 | ~131 GB | ~40-60 | Highest quality, complex multi-step tasks | [Deploy](mixtral-8x22b-instruct/README.md) |

Tokens/sec measured on NVIDIA H200 GPUs, single-user workload. MoE models (Mixtral) activate only a subset of parameters per token, giving faster inference than dense models of similar quality.

**Recommendations by use case:**

- **Development/testing**: Qwen 2.5 7B — fastest inference, minimal GPU requirements
- **Production OpenCode workflows**: Mixtral 8x7B — excellent balance of speed and quality
- **Complex reasoning tasks**: Mixtral 8x22B — best quality, requires multi-GPU setup
- **Multi-user scenarios**: Deploy multiple Qwen 2.5 7B instances on separate GPUs

## Skill Comprehension

All validated models are evaluated for their ability to work with [Agentic Packs](https://github.com/RHEcosystemAppEng/agentic-collections) skills via MCP (Model Context Protocol). A model must demonstrate:

1. Understanding skill descriptions and knowing when to invoke them
2. Parsing skill parameters correctly
3. Executing multi-step workflows using multiple skills
4. Maintaining context across skill invocations
5. Handling error responses from skills appropriately

Models that fail to properly interpret MCP server responses or execute skill invocations are not recommended for agentic workflows.

## Common Configuration Changes

### Single GPU to Multi-GPU

```yaml
# In servingruntime.yaml
args:
  - --tensor-parallel-size=2  # Change from 1 to 2+
resources:
  limits:
    nvidia.com/gpu: "2"  # Match tensor-parallel-size
```

### Adjust Context Window

```yaml
# In servingruntime.yaml
args:
  - --max-model-len=16384  # Increase from 8192
```

> **Extending beyond the model's native context:** If you set `--max-model-len` higher than the model's `max_position_embeddings` (declared in its `config.json`), vLLM will refuse to start with a `ValueError`. To override this check, add the environment variable `VLLM_ALLOW_LONG_MAX_MODEL_LEN: "1"` to the ServingRuntime container. Use with caution — exceeding the model's trained context length may degrade output quality or cause instability.

### Reduce Memory Usage

```yaml
# In servingruntime.yaml
args:
  - --gpu-memory-utilization=0.80  # Reduce from 0.90
```

## Deployment Order

When deploying multiple models, start with smaller models and verify GPU allocation before deploying larger ones:

```bash
# Deploy smallest models first (less VRAM)
oc apply -f models/qwen-2.5-7b-instruct/servingruntime.yaml
oc apply -f models/qwen-2.5-7b-instruct/inferenceservice.yaml
oc apply -f models/qwen-2.5-7b-instruct/route-inferenceservice.yaml

# Verify GPU allocation before deploying larger models
oc describe nodes | grep nvidia.com/gpu
```

## Verification

After deploying any model:

```bash
# Check deployment status
oc get pods -n llm-models

# Get model endpoint
oc get routes -n llm-models

# Test health
ROUTE=$(oc get route <route-name> -n llm-models -o jsonpath='{.spec.host}')
curl -k https://$ROUTE/health
```

## Troubleshooting

### Pod Stuck in Pending

```bash
# Check GPU availability
oc describe nodes | grep -A 5 "Allocated resources" | grep nvidia.com/gpu

# Check PVC status
oc get pvc -n llm-models
```

### Pod CrashLoopBackOff

```bash
# Check logs
oc logs -n llm-models <pod-name>

# Common issues:
# - Model files not found → Check PVC mount path
# - OOM (Out of Memory) → Reduce max-model-len or gpu-memory-utilization
# - GPU not available → Verify GPU Operator is running
```

## Resource Planning

| Model Size | VRAM Usage | System RAM | Concurrent Users |
|------------|------------|------------|------------------|
| 7-8B | ~16GB | 32Gi | 8-12 |
| 12-16B | ~32GB | 48Gi | 4-8 |
| 32B | ~64GB | 64Gi | 2-4 |
| 70B | ~140GB | 128Gi | 1-2 |

**Note**: VRAM usage assumes FP16/BF16 precision. Quantized models (4-bit, 8-bit) use significantly less VRAM.

## MCP Server Air-Gapped Compatibility

MCP servers targeting local infrastructure work out of the box in air-gapped environments. Cloud-dependent servers require adaptation or local substitutes.

| MCP Server | Works Air-Gapped | Notes |
|------------|:----------------:|-------|
| OpenShift MCP Server | Yes | Operates against the local cluster |
| AAP MCP Servers (6) | Yes | Operates against the local AAP instance |
| RHOAI MCP Server | Yes | Operates against local OpenShift AI |
| Podman MCP Server | Yes | Runs locally |
| AI Observability MCP | Yes | Requires observability services deployed locally |
| Red Hat Lightspeed MCP | **No** | Requires a local Insights instance or substitute |
| Red Hat Security MCP | **No** | Requires access to security.redhat.com |
| GitHub MCP Server | **No** | Use a local Gitea/GitLab instance as alternative |
