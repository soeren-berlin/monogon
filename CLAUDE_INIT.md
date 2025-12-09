# Monogon OS - Quick Reference for Claude Code

> **This is a personal fork for learning and UX/design exploration. See `MY_BACKGROUND.md` for context.**

## What Is Monogon OS?

**Monogon OS** (codename: Metropolis) is a **cluster operating system** that turns a fleet of physical servers into a unified, secure, API-driven platform for running Kubernetes workloads.

### The Problem It Solves

Traditional datacenter infrastructure requires assembling dozens of vendor tools (OS, container runtime, orchestration, monitoring, security). Monogon provides a **complete, tested-as-one-unit** software stack that eliminates:
- Configuration drift ("snowflake servers")
- Manual SSH-based administration
- Security vulnerabilities from ad-hoc changes
- Operational complexity

### Target Users

- **Platform Engineers/SREs**: Manage the cluster infrastructure
- **Developers**: Deploy applications via standard Kubernetes (don't need to know Monogon exists)
- **Industries**: Banks, healthcare, regulated environments needing on-premises infrastructure

### Key Differentiators

- **No SSH access**: All management via API (declarative, auditable)
- **Immutable OS**: System partition is read-only, cryptographically signed
- **TPM-based security**: Hardware attestation, encrypted storage
- **Opinionated**: Limited configuration options, production-ready defaults
- **Self-contained**: Includes OS, Kubernetes, security - one cohesive stack

---

## Architecture Overview

### Node-Level Components

```
┌─────────────────────────────────┐
│         NODE ARCHITECTURE       │
├─────────────────────────────────┤
│  Linux Kernel (signed)          │
│  ├─ System Filesystem (erofs)   │
│  │   └─ Read-only, verified     │
│  ├─ Data Partition (LUKS)       │
│  │   └─ Encrypted via TPM       │
│  └─ Supervision Tree            │
│      └─ All processes managed   │
│                                 │
│  Core Services:                 │
│  • Role Server                  │
│  • Network Management           │
│  • Identity/PKI                 │
│  • tconsole (TTY interface)    │
└─────────────────────────────────┘
```

### Cluster-Level Components

```
┌─────────────────────────────────┐
│      CLUSTER ARCHITECTURE       │
├─────────────────────────────────┤
│  Consensus Layer (etcd)         │
│  └─ Distributed state storage   │
│                                 │
│  Curator (leader-elected)       │
│  └─ Cluster management logic    │
│                                 │
│  Cluster API (gRPC)             │
│  └─ Management interface        │
│                                 │
│  Kubernetes                     │
│  ├─ Controllers (control plane) │
│  └─ Workers (run containers)    │
└─────────────────────────────────┘
```

### Node Roles

- **ConsensusMember**: Part of etcd cluster (stores cluster state)
- **KubernetesController**: Runs K8s control plane (scheduler, API server)
- **KubernetesWorker**: Runs application containers

Nodes can have multiple roles. Minimum viable cluster: 3 nodes with all roles.

---

## Repository Structure

```
/home/user/monogon/
├── metropolis/              # Main Monogon OS code
│   ├── cli/metroctl/       # Operator CLI tool (commands for cluster management)
│   ├── node/               # Node-level services
│   │   ├── core/           # Core node services
│   │   │   ├── consensus/  # etcd cluster consensus
│   │   │   ├── curator/    # Cluster management (leader-elected)
│   │   │   ├── roleserve/  # Spawns role-based services
│   │   │   ├── network/    # Network management
│   │   │   ├── identity/   # Node identity & certificates
│   │   │   ├── tconsole/   # Terminal console UI (physical access)
│   │   │   └── rpc/        # gRPC infrastructure
│   │   ├── kubernetes/     # K8s integration (kubelet, containerd)
│   │   └── installer/      # Installation logic
│   ├── proto/api/          # gRPC API definitions
│   │   ├── management.proto    # Cluster management API
│   │   ├── aaa.proto           # Authentication API
│   │   └── configuration.proto # Configuration types
│   ├── handbook/           # User documentation (mdBook)
│   └── test/               # End-to-end tests
│
├── osbase/                 # OS building blocks SDK
│   ├── supervisor/         # Process supervision
│   ├── logtree/           # Hierarchical logging
│   ├── tpm/               # TPM integration
│   └── [many low-level libs]
│
├── cloud/agent/           # Cloud integration
├── build/                 # Build tooling & CI
└── third_party/           # External dependencies
```

---

## Key Concepts

### 1. Declarative Management

**Imperative** (traditional):
```bash
ssh server1
sudo systemctl start nginx
sudo vi /etc/nginx/nginx.conf
```

**Declarative** (Monogon):
```yaml
node: server1
roles:
  - KubernetesWorker
state: Running
```

The system figures out how to achieve desired state. Changes are idempotent and auditable.

### 2. Node Lifecycle States

```
NEW → STANDBY → UP → DECOMMISSIONING → DECOMMISSIONED → DELETED
```

- **NEW**: Just joined, waiting for approval
- **STANDBY**: Approved, waiting for role assignment
- **UP**: Running with assigned roles
- **DECOMMISSIONING**: Being safely removed
- **DECOMMISSIONED**: Ready to delete
- **DELETED**: Removed from cluster

### 3. TPM (Trusted Platform Module)

Hardware security chip that:
- Stores encryption keys (never leave the chip)
- Verifies OS hasn't been tampered with (secure boot chain)
- Provides hardware attestation to cluster
- Unlocks encrypted data partition only if system is trusted

**TPM Modes**:
- `REQUIRED`: All nodes must have working TPM
- `OPPORTUNISTIC`: Use TPM if available
- `DISABLED`: Don't use TPM (less secure)

### 4. Log Tree (Hierarchical Logging)

Logs organized by DN (distinguished name):
```
root
├─ network
│  ├─ dhcp
│  └─ interfaces
├─ role
│  └─ kubernetes
│      ├─ kubelet
│      ├─ containerd
│      └─ cni
├─ cluster
│  ├─ consensus
│  └─ heartbeat
└─ storage
   └─ local
```

Query logs by DN: `metroctl node logs <node> --dn root.role.kubernetes`

### 5. Supervision Tree

Custom process management (not systemd). All processes are "Runnables" in a supervised tree. Failed processes automatically restart.

---

## User Interfaces

### 1. metroctl (CLI)

**Primary operator tool**. Key commands:

```bash
# Cluster management
metroctl cluster takeownership          # Become admin of new cluster
metroctl cluster configure              # Update cluster settings

# Node management
metroctl node describe                  # List all nodes
metroctl node approve <node-id>        # Approve new node
metroctl node set role add <node> <role>  # Assign role
metroctl node update <node> --image-ref ...  # Update OS
metroctl node reboot <node>            # Reboot node
metroctl node logs <node> --follow     # Stream logs

# Kubernetes integration
metroctl k8s configure --context <name>  # Set up kubectl

# Installation
metroctl install usb --output /dev/sdX  # Create bootable installer
```

### 2. tconsole (Text Console)

Visible on node's physical TTY (screen/serial):
- **Page 1 (Status)**: Node ID, IP, roles, OS version
- **Page 2 (Logs)**: Scrolling log stream

**Read-only** - no interactive commands. Press Tab to switch pages.

### 3. Cluster API (gRPC)

Three main services:

**Management API** (cluster-wide):
- `GetNodes()` - List nodes with filtering
- `ApproveNode()` - Approve new node
- `UpdateNodeRoles()` - Assign/remove roles
- `DeleteNode()` - Remove node
- `ConfigureCluster()` - Update cluster settings

**Node Management API** (per-node):
- `Logs()` - Stream logs from specific node
- `UpdateNode()` - Update OS version
- `Reboot()` - Reboot/poweroff node

**AAA API** (authentication):
- `Escrow()` - Exchange credentials for TLS certificate

All APIs use **mutual TLS** for authentication (certificates, not API keys).

---

## Typical Cluster Sizes

| Organization | Clusters | Nodes/Cluster | Total Nodes |
|--------------|----------|---------------|-------------|
| Startup      | 1        | 3-10          | 3-10        |
| Small Business | 1-2    | 10-20         | 10-40       |
| Mid-size     | 2-5      | 20-100        | 50-300      |
| Enterprise   | 5-15     | 100-500       | 500-2000    |
| Tech Giant   | 10-50+   | 500-5000+     | 5000-50000+ |

**Design sweet spot**: 2-5 clusters with 20-100 nodes each (covers 80% of users).

---

## Security Model

### Secure Boot Chain

```
Power On
  ↓
BIOS (measured by TPM)
  ↓
Bootloader (verified signature)
  ↓
Kernel (verified signature)
  ↓
System FS (verified signature)
  ↓
✓ Boot succeeds OR ✗ TPM refuses to unlock data
```

### Encrypted Storage

Data partition encrypted with LUKS. Key sealed to:
- TPM chip (physically tied to hardware)
- Specific system state (only unlocks if OS is unmodified)
- Cluster credentials (only if node is approved)

**Result**: Stealing hard drive = useless without TPM + valid OS + cluster auth.

### No SSH Access

All management via gRPC API:
- ✅ Auditable (all actions logged)
- ✅ Declarative (describe desired state)
- ✅ Programmable (automation-friendly)
- ❌ Can't SSH in to "just quickly fix" things

---

## Development Workflow

### Building Monogon

```bash
# Uses Bazel build system
bazel build //metropolis/cli/metroctl

# Run tests
bazel test //metropolis/...
```

### Running a Test Cluster

See `metropolis/test/` for end-to-end test infrastructure.

### Documentation

User handbook (mdBook): `metropolis/handbook/`

---

## Comparison to Alternatives

### vs. Traditional Linux Servers
- **Monogon**: Immutable, API-driven, no SSH
- **Traditional**: Mutable, SSH-based, manual config

### vs. Kubernetes Distributions (k3s, RKE2, etc.)
- **Monogon**: Includes the OS, one cohesive stack
- **Others**: Run on top of existing Linux distro

### vs. Cloud Platforms (AWS, GCP, Azure)
- **Monogon**: Self-hosted, on-premises
- **Cloud**: Managed service, vendor lock-in

### vs. OpenStack
- **Monogon**: Opinionated, limited config, production-ready defaults
- **OpenStack**: Highly configurable, complex, needs tuning

---

## Quick Command Reference

```bash
# Get cluster status
metroctl node describe

# Approve pending node
metroctl node approve metropolis-abc123

# Add worker role
metroctl node set role add metropolis-abc123 KubernetesWorker

# Stream logs
metroctl node logs metropolis-abc123 --follow --dn root.role.kubernetes

# Update node OS
metroctl node update metropolis-abc123 \
  --image-ref registry.example.com/monogon-os:v0.1.3@sha256:... \
  --activation-mode kexec

# Reboot node
metroctl node reboot metropolis-abc123

# Configure kubectl
metroctl k8s configure --context production
kubectl get nodes  # Now works against Monogon cluster
```

---

## Common File Locations

- **API definitions**: `metropolis/proto/api/*.proto`
- **CLI commands**: `metropolis/cli/metroctl/cmd_*.go`
- **Console UI**: `metropolis/node/core/tconsole/*.go`
- **Curator logic**: `metropolis/node/core/curator/*.go`
- **Node roles**: `metropolis/node/core/roleserve/*.go`

---

## Useful Search Patterns

```bash
# Find all gRPC service definitions
rg "^service " metropolis/proto/api/

# Find command implementations
rg "cobra.Command" metropolis/cli/metroctl/

# Find role-related code
rg "NodeRoles" --type go

# Find log DNs in use
rg 'logtree.*"root\.' --type go
```

---

## Resources

- **Handbook**: `metropolis/handbook/` (user documentation)
- **API Reference**: `metropolis/proto/api/*.proto` (gRPC definitions)
- **GitHub Issues**: https://github.com/monogon-dev/monogon (upstream)

---

## Next Steps for UX/Design Work

See `DESIGN_EXPLORATION.md` for detailed UX research and mockups based on understanding this system.
