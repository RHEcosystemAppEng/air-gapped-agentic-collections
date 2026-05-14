# Air-Gapped Agentic Collections

## Purpose

This repository is the **air-gapped companion** for [RHEcosystemAppEng/agentic-collections](https://github.com/RHEcosystemAppEng/agentic-collections). It provides documentation, pre-tested configurations, OpenShift manifests, and instructions so users can leverage the upstream skills, AgenticPaks, and MCP servers in **disconnected (air-gapped) environments**, connecting to a locally-served LLM on **Red Hat OpenShift AI**.

## Key Context

- **Upstream**: `agentic-collections` defines ~69 skills organized into 7 packs (rh-sre, rh-developer, rh-virt, ocp-admin, rh-ai-engineer, rh-automation, rh-basic) targeting different roles (SRE, developer, admin, etc.). Skills are Markdown files (`SKILL.md`) that orchestrate MCP tools.
- **This repo**: adapts that content for the air-gapped use case. The user has NO internet, deploys their own LLM on OpenShift AI (vLLM + GPU), and needs configurations, guides, and validations that work in that scenario.
- **Supported agents**: OpenCode (primary), Claude Code, Cursor. Configurations point to the local LLM endpoint instead of cloud APIs.
- **Assumed infrastructure**: OpenShift AI (RHOAI v2.25.4) with vLLM, NVIDIA GPU Operator with H200 GPUs, LVMS storage. KServe is used in RawDeployment mode (no Service Mesh/Istio) to simplify air-gapped deployment.

## Repository Structure

```
air-gapped-agentic-collections/
├── CLAUDE.md                          # (this file) Context for Claude Code
├── README.md                          # Main project documentation
├── CONTRIBUTING.md                    # Contribution guidelines
├── LICENSE                            # Apache 2.0
├── installation_guide.md              # Full step-by-step platform setup guide
├── manifests/                         # OpenShift platform manifests
│   └── llm-models/                    # Base resources for model serving
│       ├── namespace.yaml             # llm-models namespace
│       ├── pvc.yaml                   # Shared PVC (models-storage, 500Gi)
│       └── model-loader-pod.yaml      # Utility pod for uploading models to PVC
├── models/                            # Deployment configurations per model
│   ├── README.md                      # Model selection and deployment guide
│   ├── MODEL_README_TEMPLATE.md       # Template for new model documentation
│   ├── qwen-2.5-7b-instruct/         # Qwen 2.5 7B (1 GPU, ~14GB VRAM)
│   │   ├── README.md                  # Complete deployment guide
│   │   ├── servingruntime.yaml        # ServingRuntime (vLLM config)
│   │   ├── inferenceservice.yaml      # InferenceService (KServe RawDeployment)
│   │   ├── route-inferenceservice.yaml # OpenShift Route (HTTPS edge)
│   │   ├── opencode.json              # OpenCode config for this model
│   │   └── troubleshooting.md         # Troubleshooting and hardening
│   ├── mixtral-8x7b-instruct/        # Mixtral 8x7B MoE (1 GPU, ~47GB VRAM)
│   │   ├── README.md
│   │   ├── servingruntime.yaml
│   │   ├── inferenceservice.yaml
│   │   ├── route-inferenceservice.yaml
│   │   ├── opencode.json
│   │   └── troubleshooting.md
│   └── mixtral-8x22b-instruct/       # Mixtral 8x22B MoE (4 GPUs, ~131GB VRAM)
│       ├── README.md
│       ├── servingruntime.yaml
│       ├── inferenceservice.yaml
│       ├── route-inferenceservice.yaml
│       ├── opencode.json
│       └── troubleshooting.md
└── olds/                              # Deprecated / previous versions
```

## Model Deployment Pattern

Every model follows the same pattern:

1. **ServingRuntime** (`servingruntime.yaml`) - Defines HOW to serve: vLLM image, model args, GPUs, resources, tool calling (hermes parser).
2. **InferenceService** (`inferenceservice.yaml`) - Defines WHAT to serve: references the runtime and PVC. Uses `RawDeployment` (not Knative).
3. **Route** (`route-inferenceservice.yaml`) - Exposes the model externally with TLS edge termination.
4. **OpenCode config** (`opencode.json`) - Pre-tested configuration for the OpenCode agent.

All models share the same PVC (`models-storage`) and namespace (`llm-models`).

## Conventions

- **Language**: documentation and code are written in English.
- **Credentials**: NEVER hardcoded. Always use `${ENV_VAR}` or `{env:VAR}` (OpenCode syntax) in configurations. `.env` files are in `.gitignore`.
- **Models**: weights go in `models/cache/` (gitignored). Only manifests, configs, and documentation are versioned.
- **Endpoints**: configurations include real URLs from the reference lab. Users must replace them with their own cluster URLs.
- **Validation**: each model includes a README with test steps (`curl` against the API).
- **Tool calling**: all models are configured with `--enable-auto-tool-choice --tool-call-parser hermes` for skills/MCP support.
- **No full KServe/Knative**: `deploymentMode: RawDeployment` is used to avoid the Service Mesh dependency (4 extra operators that are hard to mirror in air-gapped environments).

## Validated Models

| Model | Parameters | Architecture | GPUs | VRAM | Context | Status |
|-------|-----------|-------------|------|------|---------|--------|
| Qwen 2.5 7B Instruct | 7B | Dense | 1 | ~14 GB | 32K | Validated |
| Mixtral 8x7B Instruct | 47B (13B active) | MoE | 1 | ~47 GB | 32K | Validated |
| Mixtral 8x22B Instruct | 141B (39B active) | MoE | 4 | ~131 GB | 64K | Validated |

## Typical Workflow

1. Install platform operators: GPU Operator + RHOAI (see [main README](README.md)).
2. Create shared namespace and PVC (`manifests/llm-models/`).
3. Pre-download model on an internet-connected machine, transfer to PVC via `model-loader` pod.
4. Deploy model: `oc apply -f models/<model>/servingruntime.yaml && oc apply -f models/<model>/inferenceservice.yaml && oc apply -f models/<model>/route-inferenceservice.yaml`.
5. Verify with `curl -k https://<route>/health`.
6. Copy `opencode.json` to your project and adjust `baseURL`.
7. Install upstream skills with Lola and execute.

## Relationship with Upstream

- We do **NOT** duplicate upstream skills. We reference, adapt, and document the differences.
- If an upstream skill doesn't work in air-gapped (e.g., requires an internet API), we document it and propose alternatives.
- MCPs that require cloud service access (Red Hat Lightspeed, Red Hat Security MCP, GitHub MCP) need adaptations or local substitutes.

## Development Notes

- When adding support for a new model, create a directory under `models/<model>/` by copying manifests from an existing model (e.g., `qwen-2.5-7b-instruct/`) and adjusting: runtime name, model path, tensor-parallel-size, resources and limits.
- Each new model needs: `servingruntime.yaml`, `inferenceservice.yaml`, `route-inferenceservice.yaml`, `opencode.json`, `README.md`.
- The reference lab environment uses a Dell PowerEdge XE9680L with 8x NVIDIA H200 (143GB VRAM each), 224 cores, 2TB RAM, LVMS storage.
