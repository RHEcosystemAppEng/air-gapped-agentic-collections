<!-- 
  MODEL README TEMPLATE
  
  Copy this file into models/<model-directory>/README.md when adding a new model.
  Replace all {{PLACEHOLDER}} values with model-specific information.
  See CONTRIBUTING.md for the full checklist of files required per model.
-->

# {{MODEL_DISPLAY_NAME}} - Deployment Guide

## Model Information

- **Model**: {{MODEL_DISPLAY_NAME}}
- **Architecture**: {{ARCHITECTURE}} <!-- e.g., Dense, Mixture of Experts (MoE) - 8 experts, 2 active per token -->
- **Parameters**: {{TOTAL_PARAMS}} <!-- e.g., 7 billion, or "141 billion total, ~39 billion active" for MoE -->
- **HuggingFace ID**: `{{HF_MODEL_ID}}` <!-- e.g., Qwen/Qwen2.5-7B-Instruct -->
- **Context Window**: {{CONTEXT_WINDOW}} tokens
- **License**: {{LICENSE}} <!-- e.g., Apache 2.0, Llama Community License -->
- **GPU Requirements**: {{GPU_REQUIREMENTS}} <!-- e.g., 1x NVIDIA GPU with 14GB+ VRAM -->
- **VRAM Usage**: ~{{VRAM_USAGE}}GB
- **Use Case**: {{USE_CASES}} <!-- e.g., Code generation, multilingual, reasoning -->

## Prerequisites

Before starting, ensure the following are ready:

- **OpenShift Cluster**: Access with cluster-admin privileges
- **GPU Operator**: Installed with GPUs available
- **Red Hat OpenShift AI**: Installed (DataScienceCluster ready)
- **Namespace and Storage**: Created per [main documentation](../README.md)
- **HuggingFace CLI**: Installed and authenticated

### Verify GPU Availability

```bash
oc describe nodes | awk '/Capacity:/,/Allocatable:/ {if (/nvidia.com\/gpu/) print "Capacity:", $0} /Allocatable:/,/Allocated resources:/ {if (/nvidia.com\/gpu/ && !/Capacity:/) print "Allocatable:", $0}'
```

---

## Deployment Steps

### Step 1: Download Model (Internet-Connected Machine)

<!-- If the model requires license acceptance, add a note here explaining how to request access on HuggingFace -->

```bash
hf download {{HF_MODEL_ID}} \
  --local-dir ./models/cache/{{VENDOR}}/{{MODEL_DIR_NAME}}

ls -lh ./models/cache/{{VENDOR}}/{{MODEL_DIR_NAME}}/
```

> **Note**: `./models/cache` is excluded from git via `.gitignore`. Ensure you have at least {{DISK_SPACE_REQUIRED}} of free disk space.

---

### Step 2: Upload Model to OpenShift PVC

> If the machine where you downloaded the model does not have direct `oc` access to the cluster (e.g., you connect through a bastion host), transfer the model directory to that bastion first.

```bash
# Create destination directory in PVC
oc exec -n llm-models model-loader -- mkdir -p /mnt/models/{{VENDOR}}/{{MODEL_DIR_NAME}}

# Copy model to PVC
oc rsync --progress ./models/cache/{{VENDOR}}/{{MODEL_DIR_NAME}}/ \
  llm-models/model-loader:/mnt/models/{{VENDOR}}/{{MODEL_DIR_NAME}}/

# Verify model files are present
oc exec -n llm-models model-loader -- ls -lh /mnt/models/{{VENDOR}}/{{MODEL_DIR_NAME}}/
```

---

### Step 3: Deploy Model

```bash
oc apply -f models/{{MODEL_DIRECTORY}}/servingruntime.yaml
oc apply -f models/{{MODEL_DIRECTORY}}/inferenceservice.yaml
oc apply -f models/{{MODEL_DIRECTORY}}/route-inferenceservice.yaml
```

Verify all resources are created:

```bash
oc get servingruntime,inferenceservice,route -n llm-models
```

---

### Step 4: Monitor Deployment

```bash
# Watch pod status (model loading takes {{LOADING_TIME}})
oc get pods -n llm-models -l serving.kserve.io/inferenceservice={{INFERENCESERVICE_NAME}} -w

# Follow logs — wait for "Application startup complete"
POD=$(oc get pods -n llm-models -l serving.kserve.io/inferenceservice={{INFERENCESERVICE_NAME}} -o name | head -1)
oc logs -f $POD -n llm-models
```

---

### Step 5: Verify

```bash
ROUTE_URL=$(oc get route {{ROUTE_NAME}} -n llm-models -o jsonpath='{.spec.host}')

# Health check
curl -k https://$ROUTE_URL/health

# List models
curl -k https://$ROUTE_URL/v1/models

# Test chat completion
curl -k https://$ROUTE_URL/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "{{SERVED_MODEL_NAME}}",
    "messages": [
      {"role": "user", "content": "Explain Kubernetes in one sentence."}
    ],
    "max_tokens": 100,
    "temperature": 0.7
  }'
```

---

### Step 6: GPU and Performance Validation

```bash
POD=$(oc get pods -n llm-models -l serving.kserve.io/inferenceservice={{INFERENCESERVICE_NAME}} -o name | head -1)
oc exec $POD -c kserve-container -- nvidia-smi
curl -k https://$ROUTE_URL/metrics
```

---

## OpenCode Configuration

Copy the pre-tested configuration to your project directory and update the `baseURL`:

```bash
cp models/{{MODEL_DIRECTORY}}/opencode.json.example /path/to/your/project/opencode.json
```

Get your route URL and edit the copied `opencode.json`:

```bash
ROUTE_URL=$(oc get route {{ROUTE_NAME}} -n llm-models -o jsonpath='{.spec.host}')
echo "https://$ROUTE_URL/v1"
```

```json
{
  "$schema": "https://opencode.ai/config.json",
  "provider": {
    "{{PROVIDER_ID}}": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "{{PROVIDER_DISPLAY_NAME}}",
      "options": {
        "baseURL": "https://<YOUR-ROUTE-URL>/v1"
      },
      "models": {
        "{{SERVED_MODEL_NAME}}": {
          "name": "{{MODEL_DISPLAY_NAME}} (Air-Gapped)",
          "limit": {
            "context": {{CONTEXT_LIMIT}},
            "output": {{OUTPUT_LIMIT}}
          }
        }
      }
    }
  },
  "model": "{{PROVIDER_ID}}/{{SERVED_MODEL_NAME}}"
}
```

### Token Limit Tuning

OpenCode loads skills, system prompts, and conversation history into the context window. If you see context overflow errors:

1. Reduce `limit.output` (e.g., from 2048 to 1024 or 512)
2. Uninstall unused skills (`lola uninstall <module>`)

Lower `output` = shorter responses but more room for skill context.

---

## Configuration Reference

### ServingRuntime

| Parameter | Value | Purpose |
|-----------|-------|---------|
| Runtime Name | `{{RUNTIME_NAME}}` | ServingRuntime identifier |
| Container Image | `vllm/vllm-openai:v0.8.5` | vLLM OpenAI-compatible server |
| Model Path | `/mnt/models/{{VENDOR}}/{{MODEL_DIR_NAME}}` | Location in PVC |
| GPUs | {{GPU_COUNT}} | Number of GPUs allocated |
| Tensor Parallel Size | {{TENSOR_PARALLEL_SIZE}} | GPU parallelism (must match GPU count) |
| Max Model Length | {{MAX_MODEL_LEN}} | Context window size in tokens |
| GPU Memory Utilization | {{GPU_MEM_UTIL}} | Percentage of VRAM to use |

### Resource Allocation

```yaml
resources:
  requests:
    cpu: "{{CPU_REQUEST}}"
    memory: {{MEM_REQUEST}}
    nvidia.com/gpu: "{{GPU_COUNT}}"
  limits:
    cpu: "{{CPU_LIMIT}}"
    memory: {{MEM_LIMIT}}
    nvidia.com/gpu: "{{GPU_COUNT}}"
```

---

## Performance Expectations

<!-- Measured on your test hardware. Adjust values to match your observations. -->

- **First Token Latency (TTFT)**: {{TTFT}} ms
- **Generation Speed**: {{TOKENS_PER_SEC}} tokens/second
- **VRAM Usage**: ~{{VRAM_USAGE}}GB
- **System RAM Usage**: ~{{RAM_USAGE}}GB
- **Concurrent Requests**: {{CONCURRENT_USERS}} users (estimate)
- **Model Loading Time**: {{LOADING_TIME}}

---

## Scaling

### Horizontal (Multiple Replicas)

```bash
oc edit inferenceservice {{INFERENCESERVICE_NAME}} -n llm-models
# Set minReplicas and maxReplicas to desired count
```

Each replica requires {{GPU_COUNT}} GPU(s). Ensure your cluster has enough GPUs before scaling.

### Vertical (Context Window)

Reduce `--max-model-len` in the ServingRuntime to increase concurrent request capacity, or increase it for longer contexts (requires more VRAM):

```bash
oc edit servingruntime {{RUNTIME_NAME}} -n llm-models
# Adjust --max-model-len, then restart the pod:
oc delete pod -n llm-models -l serving.kserve.io/inferenceservice={{INFERENCESERVICE_NAME}}
```

---

## Cleanup

```bash
oc delete inferenceservice {{INFERENCESERVICE_NAME}} -n llm-models
oc delete route {{ROUTE_NAME}} -n llm-models
oc delete servingruntime {{RUNTIME_NAME}} -n llm-models
```

This removes the deployment but keeps the model files in the PVC. To also remove model files, delete `/mnt/models/{{VENDOR}}/{{MODEL_DIR_NAME}}/` from the PVC using the model-loader pod.

---

## References

- **HuggingFace Model Card**: {{HF_MODEL_URL}}
- **vLLM Documentation**: https://docs.vllm.ai/
- **License**: {{LICENSE_URL}}
