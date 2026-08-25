# Nutanix Infrastructure Provisioning Provider (FailRecoProj)

`FailRecoProj` is an infrastructure provider for **Kubernetes Cluster API (CAPI)** tailored for **Nutanix Cloud Infrastructure (NCI)** and **Prism Central**. This project enables declarative creation, scaling, lifecycle management, and failure recovery of Kubernetes clusters on Nutanix infrastructure.

---

## 🌟 Key Features

- **Declarative Infrastructure Provisioning**: Define Kubernetes clusters and worker node pools using Kubernetes-native Custom Resource Definitions (CRDs).
- **Nutanix Prism Central Integration**: Interacts directly with Nutanix Prism Central v3 & v4 APIs to provision Virtual Machines, subnets, categories, and volume disks.
- **Automated Failure Recovery**: Integrates with Cluster API MachineHealthChecks to detect unresponsive nodes and automatically replace failed infrastructure.
- **Multi-Category & Subnet Tagging**: Assign Nutanix categories and network subnets dynamically to provisioned control-plane and worker VMs.
- **Custom Image Lookup**: Supports dynamic VM template image lookup based on Kubernetes version tags.

---

## 🏗️ Architecture & Custom Resources

The provider introduces three primary Custom Resource Definitions (CRDs):

1. **`NutanixCluster`**: Manages cluster-wide infrastructure settings such as the Nutanix Prism Central endpoint, credentials, and control plane endpoint configurations.
2. **`NutanixMachine`**: Represents an individual Virtual Machine on Nutanix NCI, specifying CPU, memory, disk sizes, subnets, categories, and user data (cloud-init).
3. **`NutanixMachineTemplate`**: Defines immutable templates used by `KubeadmControlPlane` and `MachineDeployment` resources to scale worker and control-plane nodes.

---

## 📋 Prerequisites

Before running or deploying the provider, ensure you have the following installed:

- **Go**: Version 1.25 or higher
- **Kubernetes CLI (`kubectl`)**: Version 1.28+
- **`clusterctl`**: Cluster API CLI tool
- **Nutanix Prism Central**: Access to a Nutanix Prism Central environment with valid API credentials.

---

## 🚀 Quickstart & Build Instructions

### 1. Build the Binary
To compile the infrastructure provider controller manager binary locally:

```bash
# Build the binary
go build -o manager main.go

# Verify binary help menu and flags
./manager --help
```

Or using the standard `Makefile`:

```bash
make manager
```

### 2. Environment Configuration
Set up your Nutanix Prism Central connection parameters via environment variables or Kubernetes Secret:

```bash
export NUTANIX_ENDPOINT="prism-central.example.com"
export NUTANIX_USER="admin"
export NUTANIX_PASSWORD="YourPassword"
export NUTANIX_INSECURE="true" # Set to false in production with valid TLS certs
```

### 3. Run Controller Locally
To run the provider locally targeting a development Kubernetes context:

```bash
./manager --leader-elect=false --v=2
```

---

## 📦 Directory Structure

```text
.
├── api/             # API types & CRD definitions (v1beta1)
├── config/          # Kustomize manifests for CRDs, RBAC, and manager deployment
├── controllers/     # Controller reconciliation logic for NutanixCluster & NutanixMachine
├── pkg/             # Internal helper packages (client wrapper, caching, utilities)
├── templates/       # Cluster API cluster templates and manifests
├── tools/           # Automation and image builder utilities
├── main.go          # Entry point for the controller manager
└── Makefile         # Build, test, and code generation commands
```

---

## 🧪 Testing & Code Quality

Run tests using Go toolchain:

```bash
# Run unit tests
go test ./pkg/... ./controllers/...

# Run code linter
golangci-lint run
```

---

## 📜 License

Licensed under the [Apache License, Version 2.0](LICENSE).
