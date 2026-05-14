# Air-Gapped Red Hat Agentic Collections Setup

This repository documents how to use the [Red Hat Agentic Packs](https://github.com/RHEcosystemAppEng/agentic-collections) in air-gapped (disconnected) environments, including the deployment of multiple LLM models and their recommended configurations for efficient and correct usage on Red Hat OpenShift AI.

## Problem Statement

The [Red Hat Agentic Packs](https://github.com/RHEcosystemAppEng/agentic-collections) provide AI-driven skills for operating Red Hat platforms — OpenShift, Ansible Automation Platform, OpenShift Virtualization, RHOAI, and more — through coding agents like OpenCode, Claude Code, or Cursor.

These skills require an LLM backend. In standard setups, that backend is a cloud-hosted API. In air-gapped enterprise environments — common in regulated industries, government, and defense — there is no internet access. The LLM must be deployed locally, and every dependency (operators, container images, model weights) must be pre-staged.

This repository provides the deployment manifests, model configurations, and step-by-step instructions to stand up that local LLM infrastructure on OpenShift AI and connect it to the Agentic Packs.

## Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                     Air-Gapped Environment                      │
│                                                                 │
│  ┌─────────────┐   OpenAI-compatible    ┌─────────────────────┐ │
│  │ AI Agent    │ ──── API (v1) ───────> │ OpenShift AI        │ │
│  │ (OpenCode   │                        │  vLLM               │ │
│  │  Claude Code│                        │  RawDeployment      │ │
│  │  Cursor)    │                        │  NVIDIA GPU         │ │
│  └──────┬──────┘                        └─────────────────────┘ │
│         │                                                       │
│         │ MCP Protocol                                          │
│         ▼                                                       │
│  ┌─────────────┐  ┌──────────┐  ┌────────────────────────────┐  │
│  │ OpenShift   │  │ AAP MCP  │  │ Other local MCP Servers    │  │
│  │ MCP Server  │  │ Servers  │  │ (RHOAI, Podman, etc.)      │  │
│  └─────────────┘  └──────────┘  └────────────────────────────┘  │
│                                                                 │
│  Infrastructure: OCP · RHOAI · GPU Operator · LVMS              │
└─────────────────────────────────────────────────────────────────┘
```

**Key design decisions:**

- **RawDeployment** instead of full Knative/KServe: avoids the Service Mesh (Istio) dependency, which requires 4 additional operators that are difficult to mirror in air-gapped environments.
- **Shared PVC** for all models: a single `PersistentVolumeClaim` (`models-storage`, 500Gi) hosts the weights for all deployed models in the `llm-models` namespace.
- **vLLM with tool calling**: all models are configured with `--enable-auto-tool-choice --tool-call-parser hermes` for native Agentic Packs and MCP support.

## Installation Guide

> **[installation_guide.md](installation_guide.md)** — Complete step-by-step walkthrough from cluster access to running OpenCode with a deployed model.

The guide covers:

1. Verify cluster access
2. Install NVIDIA GPU Operator
3. Install Red Hat OpenShift AI (RawDeployment mode)
4. Create namespace and shared storage
5. Download and upload model weights (tarball-based air-gapped transfer)
6. Verify platform readiness
7. Choose and deploy a model
8. Configure OpenCode and install Agentic Skills

## Models

We have tested and validated several models with the Agentic Packs in air-gapped environments. Each model has been verified for tool calling support, inference performance, and skill comprehension.

For the full compatibility matrix with deployment instructions, see the **[Models Guide](models/README.md)**.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on adding new models, validating upstream skills in air-gapped environments, and submitting changes.

## References

- [Red Hat Agentic Packs (upstream)](https://github.com/RHEcosystemAppEng/agentic-collections) — Original repository with all skills and packs
- [OpenShift MCP Server](https://github.com/RHEcosystemAppEng/openshift-mcp-server) — MCP server for OpenShift operations
- [Lola Package Manager](https://github.com/RedHatProductSecurity/lola) — Package manager for installing Agentic Packs skills
- [Red Hat OpenShift AI Documentation](https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/) — RHOAI docs
- [vLLM Documentation](https://docs.vllm.ai/) — Inference engine used for model serving
- [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) — Protocol specification

## Authors

- [Alejandro Villegas](https://github.com/r2dedios) — Red Hat

## License

[Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0)
