# Installation Guide

This guide walks through the complete setup of an air-gapped environment for serving LLMs on Red Hat OpenShift AI — from cluster verification to running OpenCode with a deployed model. Every command is designed for copy-paste execution.

For an overview of the project and its architecture, see the [main README](README.md).

---

## Prerequisites

### Infrastructure

- **Red Hat OpenShift Container Platform** >= 4.19
- **NVIDIA GPUs** available on at least one worker node (any NVIDIA GPU supported by the GPU Operator)
- **Storage** — a StorageClass that supports **ReadWriteMany** (RWX) access mode with at least **500Gi** of available capacity for model weights (e.g., ODF, NFS, LVMS with shared volumes)
- **HuggingFace account** — required to download model weights from [huggingface.co](https://huggingface.co). Some models (e.g., Llama, Gemma) also require accepting a license agreement before download

> **:warning: Note**: For air-gapped environments, all operator images and catalogs must be mirrored to your internal registry before proceeding. You must also mirror the vLLM serving image — see [Mirror the vLLM Serving Image](#mirror-the-vllm-serving-image) below.

### Operators

- **NVIDIA GPU Operator** — manages GPU drivers, device plugins, and monitoring on OpenShift nodes
- **Red Hat OpenShift AI (RHOAI)** — provides the model serving framework (KServe, ServingRuntime, InferenceService)

### Workstation

- **`oc` CLI** — OpenShift client with cluster-admin access
- **`podman`** — for running container-based MCP servers locally
- **`huggingface-cli`** (`pip install huggingface_hub`) — for downloading model weights
- **AI agent** — [OpenCode](https://opencode.ai), [Claude Code](https://docs.anthropic.com/en/docs/claude-code), or [Cursor](https://cursor.com) to consume the Agentic Packs skills

---

## Mirror the vLLM Serving Image

The ServingRuntime manifests reference `vllm/vllm-openai:v0.8.5` from Docker Hub. In an air-gapped cluster, this image must be mirrored to your internal registry before deploying any model.

**On an internet-connected machine:**

```bash
# Pull the pinned vLLM image
podman pull docker.io/vllm/vllm-openai:v0.8.5

# Tag for your internal registry
podman tag docker.io/vllm/vllm-openai:v0.8.5 <YOUR-REGISTRY>/vllm/vllm-openai:v0.8.5

# Push to internal registry
podman push <YOUR-REGISTRY>/vllm/vllm-openai:v0.8.5
```

After mirroring, update the `image:` field in each ServingRuntime manifest to point to your internal registry:

```yaml
# In models/*/servingruntime.yaml
image: <YOUR-REGISTRY>/vllm/vllm-openai:v0.8.5
```

---

## Platform Setup

### 1. Verify Cluster Access

```bash
oc whoami
oc auth can-i create namespaces --all-namespaces
```

### 2. Install NVIDIA GPU Operator

```bash
# Create namespace
cat <<'EOF' | oc apply -f -
apiVersion: v1
kind: Namespace
metadata:
  name: nvidia-gpu-operator
EOF

# Create OperatorGroup
cat <<'EOF' | oc apply -f -
apiVersion: operators.coreos.com/v1
kind: OperatorGroup
metadata:
  name: nvidia-gpu-operator
  namespace: nvidia-gpu-operator
spec:
  targetNamespaces:
    - nvidia-gpu-operator
EOF

# Create Subscription
cat <<'EOF' | oc apply -f -
apiVersion: operators.coreos.com/v1alpha1
kind: Subscription
metadata:
  name: gpu-operator-certified
  namespace: nvidia-gpu-operator
spec:
  channel: stable
  installPlanApproval: Automatic
  name: gpu-operator-certified
  source: certified-operators
  sourceNamespace: openshift-marketplace
EOF

# Wait for the operator to install
until oc get csv -n nvidia-gpu-operator 2>/dev/null | grep -q gpu-operator-certified; do
  echo "Waiting for GPU Operator CSV..."
  sleep 10
done
CSV_NAME=$(oc get csv -n nvidia-gpu-operator -o name | grep gpu-operator-certified)
oc wait --for=jsonpath='{.status.phase}'=Succeeded $CSV_NAME -n nvidia-gpu-operator --timeout=300s

# Create ClusterPolicy
cat <<'EOF' | oc apply -f -
apiVersion: nvidia.com/v1
kind: ClusterPolicy
metadata:
  name: gpu-cluster-policy
spec:
  operator:
    defaultRuntime: crio
  driver:
    enabled: true
  toolkit:
    enabled: true
  devicePlugin:
    enabled: true
  dcgmExporter:
    enabled: true
  gfd:
    enabled: true
  migManager:
    enabled: true
  nodeStatusExporter:
    enabled: true
EOF

# Verify GPU nodes are detected (may take 5-10 minutes)
echo "Waiting for GPU nodes to be labeled..."
until oc get nodes -l nvidia.com/gpu.present=true 2>/dev/null | grep -q Ready; do
  sleep 15
done
oc get nodes -l nvidia.com/gpu.present=true
```

### 3. Install Red Hat OpenShift AI (RHOAI)

```bash
# Create namespace
cat <<'EOF' | oc apply -f -
apiVersion: v1
kind: Namespace
metadata:
  name: redhat-ods-operator
EOF

# Create Subscription (OperatorGroup is auto-created by RHOAI — do NOT create one manually)
cat <<'EOF' | oc apply -f -
apiVersion: operators.coreos.com/v1alpha1
kind: Subscription
metadata:
  name: rhods-operator
  namespace: redhat-ods-operator
spec:
  channel: stable
  installPlanApproval: Automatic
  name: rhods-operator
  source: redhat-operators
  sourceNamespace: openshift-marketplace
EOF

# Wait for the operator to install
until oc get csv -n redhat-ods-operator 2>/dev/null | grep -q rhods-operator; do
  echo "Waiting for RHOAI CSV..."
  sleep 10
done
CSV_NAME=$(oc get csv -n redhat-ods-operator -o name | grep rhods-operator)
oc wait --for=jsonpath='{.status.phase}'=Succeeded $CSV_NAME -n redhat-ods-operator --timeout=300s

# Create DataScienceCluster (KServe disabled — no Service Mesh needed)
cat <<'EOF' | oc apply -f -
apiVersion: datasciencecluster.opendatahub.io/v1
kind: DataScienceCluster
metadata:
  name: default-dsc
spec:
  components:
    codeflare:
      managementState: Removed
    dashboard:
      managementState: Managed
    datasciencepipelines:
      managementState: Managed
    kserve:
      managementState: Managed
      serving:
        ingressGateway:
          certificate:
            type: SelfSigned
        managementState: Unmanaged
        name: knative-serving
    modelmeshserving:
      managementState: Removed
    ray:
      managementState: Removed
    trustyai:
      managementState: Removed
    workbenches:
      managementState: Managed
EOF

# Wait for RHOAI components to initialize
echo "Waiting for RHOAI pods..."
sleep 30
oc get pods -n redhat-ods-applications
```

### 4. Create Model Namespace and Storage

```bash
# Create the namespace and shared PVC for model storage
oc apply -f manifests/llm-models/namespace.yaml
oc apply -f manifests/llm-models/pvc.yaml

# Create the utility pod used to upload model weights to the PVC
oc apply -f manifests/llm-models/model-loader-pod.yaml
oc wait --for=condition=Ready pod/model-loader -n llm-models --timeout=120s
```

### 5. Download and Upload Model Weights

This step happens on an **internet-connected machine**. You will download the model, package it, transfer it to the air-gapped environment, and upload it to the PVC.

#### 5.1. Authenticate with HuggingFace

```bash
pip install huggingface-hub

# Login (paste your access token when prompted)
hf auth login

# Verify authentication
hf auth whoami
```

> **Gated Models:** Some models (Llama, Gemma, etc.) require license approval before downloading:
> 1. Visit the model's HuggingFace page (e.g., `https://huggingface.co/<model-id>`)
> 2. Click **"Request access to model"** and accept the license agreement
> 3. Create an access token at https://huggingface.co/settings/tokens (must have `read` permission)

#### 5.2. Download Model

```bash
# Configure variables for your model
export HF_MODEL_ID="Qwen/Qwen2.5-7B-Instruct"         # HuggingFace model ID
export MODEL_VENDOR="Qwen"                              # Vendor directory name
export MODEL_NAME="Qwen2.5-7B-Instruct"                 # Model directory name

# Download model to cache directory (gitignored)
hf download ${HF_MODEL_ID} \
  --local-dir ./models/cache/${MODEL_VENDOR}/${MODEL_NAME}

# Verify download
ls -lh ./models/cache/${MODEL_VENDOR}/${MODEL_NAME}/
```

> **If you get "Access denied":** verify you accepted the license on the model's HuggingFace page, check your token has `read` permission, and confirm login with `hf auth whoami`.

#### 5.3. Package for Air-Gapped Transfer

> **Disk space planning:** packaging creates a tarball alongside the downloaded weights, so you need roughly **2x the model size** in free disk space on the internet-connected machine. Reference sizes:
>
> | Model | Download | Peak Staging (download + tarball) |
> |-------|----------|----------------------------------|
> | Qwen 2.5 7B | ~15 GB | ~30 GB |
> | Mixtral 8x7B | ~94 GB | ~188 GB |
> | Mixtral 8x22B | ~280 GB | ~560 GB |

```bash
export TARBALL_NAME="${MODEL_NAME}.tar.gz"

# Create tarball (maintains vendor/model directory structure)
tar -czf ${TARBALL_NAME} -C ./models/cache .

# Verify tarball
ls -lh ${TARBALL_NAME}
```

#### 5.4. Transfer to Air-Gapped Environment

Transfer the tarball to a machine with `oc` access to the OpenShift cluster. Use whatever method your environment allows:

```bash
# Example: scp to bastion host
scp ${TARBALL_NAME} user@bastion:/tmp/
```

#### 5.5. Upload to PVC via model-loader Pod

On the machine with `oc` access (bastion or direct):

```bash
export TARBALL_NAME="Qwen2.5-7B-Instruct.tar.gz"   # Match the tarball you transferred

# Copy tarball to PVC through the model-loader pod (created in Step 4)
oc cp ${TARBALL_NAME} llm-models/model-loader:/mnt/models/

# Extract inside the pod
oc exec -n llm-models model-loader -- tar -xzf /mnt/models/${TARBALL_NAME} -C /mnt/models/

# Remove tarball to reclaim space
oc exec -n llm-models model-loader -- rm /mnt/models/${TARBALL_NAME}

# Verify model files are extracted correctly
oc exec -n llm-models model-loader -- find /mnt/models/ -maxdepth 3 -type f | head -20
```

> **Note:** The PVC can hold multiple models. Repeat this process for each model, maintaining the vendor directory structure (e.g., `/mnt/models/Qwen/`, `/mnt/models/mistralai/`). For model-specific download commands and expected file counts, see each model's README in `models/<model-name>/`.

### 6. Verify Platform Readiness

```bash
# Check all operators are healthy
oc get csv -n nvidia-gpu-operator | grep Succeeded
oc get csv --all-namespaces | grep rhods-operator | grep Succeeded

# Check GPU availability
oc get nodes -l nvidia.com/gpu.present=true -o custom-columns=NAME:.metadata.name,GPUS:.status.capacity.'nvidia\.com/gpu'

# Check model namespace and storage
oc get pvc -n llm-models
oc get pod model-loader -n llm-models
```

**Expected Output:**
```
GPU Operator: Succeeded
RHOAI Operator: Succeeded
DataScienceCluster: Ready
GPU Nodes: 1 or more nodes with GPUs
RHOAI Pods: All Running (dashboard, pipelines, model-controller, etc.)
```

> **Note**: KServe components will NOT be present (intentionally disabled). Model serving uses RawDeployment mode with standard Kubernetes Deployments.

### 7. Choose and Deploy a Model

The platform is now ready to serve models. Choose which LLM to deploy based on your available GPU resources and use case.

Go to the **[Models Guide](models/README.md)** to see the full compatibility matrix, pick a model, and follow its deployment instructions.

---

## Configure OpenCode

Once a model is deployed and accessible via its OpenShift Route, configure OpenCode to use it.

### 1. Get Your Model's Route URL

```bash
# Example for Qwen 2.5 7B
ROUTE_URL=$(oc get route qwen-2-5-7b-inference -n llm-models -o jsonpath='{.spec.host}')
echo "https://$ROUTE_URL/v1"
```

### 2. Copy the Pre-Tested Configuration

Each model directory includes an `opencode.json.example` file. Copy it to your project as `opencode.json`:

```bash
cp models/qwen-2.5-7b-instruct/opencode.json.example /path/to/your/project/opencode.json
```

### 3. Update the Base URL

Edit the `opencode.json` and replace the `baseURL` with your actual route:

```json
{
  "provider": {
    "openshift-ai-qwen": {
      "options": {
        "baseURL": "https://<YOUR-ROUTE-URL>/v1"
      }
    }
  }
}
```

### 4. Set KUBECONFIG (Required for MCP Servers)

OpenCode needs cluster access for MCP server integration:

```bash
export KUBECONFIG=/path/to/your/kubeconfig
```

### 5. Run OpenCode

```bash
cd /path/to/your/project
opencode
```

> **Important**: Always run OpenCode from your **project directory**, not from this repository root. OpenCode loads context from the current directory — running from the repo root loads all documentation and model files, easily exceeding the model's context window.

> **`{env:VAR}` syntax**: OpenCode JSON configurations use `{env:KUBECONFIG}` to reference environment variables. This is OpenCode-specific syntax — standard shell syntax `$KUBECONFIG` will **NOT** work inside `opencode.json` files.

### 6. Install Agentic Skills

Using [Lola](https://github.com/RedHatProductSecurity/lola) (the Agentic Packs package manager):

```bash
lola install -f rh-virt       # OpenShift Virtualization skills
lola install -f rh-developer   # Developer skills
lola install -f rh-sre         # SRE skills
```

### Token Limit Tuning

The `opencode.json` includes `limit.context` and `limit.output` values. If you see context overflow errors when loading many skills, reduce `limit.output`:

```json
"limit": {
  "context": 32768,
  "output": 1024
}
```

Lower `output` = shorter responses but more room for skill context. See the model-specific README for recommended values.
