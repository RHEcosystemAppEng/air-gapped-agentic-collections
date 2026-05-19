# Contributing

Thank you for your interest in contributing to the Air-Gapped Agentic Collections project. This guide covers the main ways you can help.

## Ways to Contribute

### 1. Add a New Model

The most common contribution is validating and adding a new LLM model.

**Steps:**

1. **Create a model directory** by copying an existing one as a template:

   ```bash
   cp -r models/qwen-2.5-7b-instruct models/<your-model-name>
   ```

2. **Update the manifests** in your new directory:

   | File | What to Change |
   |------|---------------|
   | `servingruntime.yaml` | Runtime name, model path, `--tensor-parallel-size`, GPU count, memory limits |
   | `inferenceservice.yaml` | InferenceService name, runtime reference |
   | `route-inferenceservice.yaml` | Route name, service reference |
   | `opencode.json.example` | Provider name, model path, `baseURL` placeholder, context/output limits |

3. **Write a `README.md`** for your model using the **[MODEL_README_TEMPLATE.md](models/MODEL_README_TEMPLATE.md)** as your starting point. Copy it into your model directory and fill in all `{{PLACEHOLDER}}` values:

   ```bash
   cp models/MODEL_README_TEMPLATE.md models/<your-model-name>/README.md
   ```

   The template covers all required sections: model information, deployment steps, OpenCode configuration, performance expectations, scaling, and cleanup.

4. **Test the deployment** end-to-end:
   - Model loads and responds to `/health`
   - Chat completions work via `curl`
   - OpenCode connects and can execute skills
   - Tool calling works (skill comprehension)

5. **Add a `troubleshooting.md`** if you encounter and solve non-obvious issues.

6. **Update `models/README.md`** with your model in the Model Selection Guide table.

#### Detailed Manifest Guide

When creating the deployment manifests for a new model, update the following parameters:

| Parameter | File | YAML Location | Value |
|-----------|------|---------------|-------|
| Runtime Name | `servingruntime.yaml` | `metadata.name` | `vllm-<model>-runtime` |
| Model Path | `servingruntime.yaml` | `args: --model` | `/mnt/models/<vendor>/<model-name>` |
| Context Length | `servingruntime.yaml` | `args: --max-model-len` | e.g., `32768`, `65536` |
| Tensor Parallelism | `servingruntime.yaml` | `args: --tensor-parallel-size` | `1` (single GPU), `2`-`4` (multi-GPU) |
| GPU Resources | `servingruntime.yaml` | `resources.limits.nvidia.com/gpu` | Must match tensor-parallel-size |
| Tool Calling | `servingruntime.yaml` | `args` | `--enable-auto-tool-choice --tool-call-parser hermes` |
| Service Name | `inferenceservice.yaml` | `metadata.name` | `<model-name>` |
| Runtime Reference | `inferenceservice.yaml` | `spec.predictor.model.runtime` | Must match ServingRuntime `metadata.name` |
| Deployment Mode | `inferenceservice.yaml` | `annotations` | `serving.kserve.io/deploymentMode: RawDeployment` |
| Route Target | `route-inferenceservice.yaml` | `spec.to.name` | Must match InferenceService service name |
| TLS Termination | `route-inferenceservice.yaml` | `spec.tls.termination` | `edge` |
| Provider/Model | `opencode.json.example` | `provider.*.options.baseURL` | `https://<YOUR-ROUTE-URL>/v1` |
| Token Limits | `opencode.json.example` | `models.*.limit` | Tune `context` and `output` for the model |

#### Common Configuration Adjustments

For multi-GPU models, increase tensor parallelism and GPU count:

```yaml
# In servingruntime.yaml
args:
  - --tensor-parallel-size=2  # Match the number of GPUs
resources:
  limits:
    nvidia.com/gpu: "2"
```

To adjust context window or memory usage:

```yaml
args:
  - --max-model-len=16384       # Context window size
  - --gpu-memory-utilization=0.80  # Reduce if hitting OOM
```

### 2. Validate Upstream Skills in Air-Gapped Environments

The upstream [Agentic Packs](https://github.com/RHEcosystemAppEng/agentic-collections) contain ~69 skills across 7 packs. Testing them in air-gapped environments with local models helps identify what works and what needs adaptation.

**What to document:**

- Which pack and skill you tested
- Which model and configuration you used
- Whether the skill executed correctly
- Any MCP server dependencies that failed without internet
- Workarounds or adaptations you applied

**Where to report:** Open an issue or submit a PR with your findings.

### 3. Improve Documentation

- Fix inaccuracies or outdated information
- Add troubleshooting entries for issues you encountered
- Improve deployment instructions for clarity

## Conventions

### File Structure

Every model directory must contain at minimum:

```
models/<model-name>/
├── servingruntime.yaml
├── inferenceservice.yaml
├── route-inferenceservice.yaml
├── opencode.json.example
└── README.md
```

### Naming

- Model directories: lowercase kebab-case (e.g., `mixtral-8x7b-instruct`)
- Kubernetes resources: lowercase with dashes (e.g., `vllm-mixtral-8x7b-runtime`)

### Language

All documentation, comments, and commit messages must be in **English**.

### Credentials

Never hardcode credentials, tokens, or cluster-specific URLs in committed files. Use:
- `${ENV_VAR}` for shell scripts and manifests
- `{env:VAR}` for OpenCode JSON configurations
- Placeholder URLs like `<YOUR-ROUTE-URL>` in documentation

### Model Weights

Model weights belong in `models/cache/` which is gitignored. Never commit `.safetensors`, `.bin`, `.gguf`, or `.ggml` files.

## Submitting Changes

1. Fork the repository
2. Create a feature branch (`git checkout -b add-model-xyz`)
3. Make your changes following the conventions above
4. Test your changes in an actual air-gapped (or simulated) environment
5. Submit a pull request with a clear description of what you added or changed

## Questions

Open an issue in the repository if you have questions or need guidance.
