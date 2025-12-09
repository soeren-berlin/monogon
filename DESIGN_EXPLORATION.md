# Monogon OS - UX/Design Exploration

> **Personal research document** - Exploring user experience design opportunities for Monogon cluster management.

## Executive Summary

Monogon OS is a technically sophisticated platform currently optimized for expert operators via CLI. This document explores how to make cluster management **visual, intuitive, and accessible** while maintaining the power and security that make Monogon unique.

### Current State
- ✅ Powerful API architecture
- ✅ Complete feature set
- ✅ Security-first design
- ⚠️ CLI-only interface (steep learning curve)
- ⚠️ Text-based console (limited information density)
- ⚠️ Expert-oriented (assumes deep technical knowledge)

### Design Opportunity
Build visual interfaces that:
1. Lower the learning curve for new operators
2. Enable at-a-glance cluster health monitoring
3. Guide users through complex workflows (approval, updates, troubleshooting)
4. Support keyboard-driven power users AND visual beginners
5. Scale from 5 nodes to 500+ nodes

---

## Table of Contents

1. [Data Visualization Concepts](#data-visualization-concepts)
2. [UI Component Mockups](#ui-component-mockups)
3. [Keyboard Accessibility Patterns](#keyboard-accessibility-patterns)
4. [Declarative Configuration System](#declarative-configuration-system)
5. [Responsive Design Considerations](#responsive-design-considerations)
6. [Design Principles](#design-principles)

---

## Data Visualization Concepts

### 1. Cluster Topology Map

**Purpose**: Show logical structure and dependencies at a glance.

```
                    CONSENSUS LAYER (etcd)
         ┌────────────────────────────────────────┐
         │   ●─────●─────●─────●─────●            │
         │   N1    N2    N3    N4    N5           │
         │   Leader─┘    │     │     │            │
         └───────────┬───┴─────┴─────┴────────────┘
                     │
              KUBERNETES CONTROL PLANE
         ┌───────────┴──────────────────────┐
         │   ●─────●─────●                  │
         │   N2    N3    N6                 │
         └───────────┬──────────────────────┘
                     │
                WORKER NODES
    ┌────────────────┴────────────────────────────┐
    │  Rack A         Rack B         Rack C       │
    │  ████████████   ████████████   ████████████ │
    │  12/12 healthy  11/12 healthy  12/12 healthy│
    └─────────────────────────────────────────────┘
```

**Key Features**:
- Hierarchical layout shows consensus → control plane → workers
- Color coding: Green (healthy), Yellow (degraded), Red (offline)
- Grouping by physical location (rack/zone)
- Interactive: Click nodes for details, hover for quick stats
- Reveals dependencies: "If N2 goes down, we lose consensus AND a controller"

**Implementation Notes**:
- Use D3.js or Cytoscape.js for interactive graph
- WebGL rendering for 500+ node clusters
- Zoom/pan for large clusters
- Export as SVG for documentation

---

### 2. Node Health Matrix (Heat Map)

**Purpose**: Scan 100+ nodes instantly for anomalies.

```
┌─────────────────────────────────────────────────────┐
│  Node Health Matrix (48 workers)                    │
│                                                      │
│  Zone A: ████████████████████████  (12 healthy)    │
│                                                      │
│  Zone B: ███████████████████████▓  (11 healthy, 1 degraded)
│                              └─ N23: Heartbeat timeout
│                                                      │
│  Zone C: ████████████████████████  (12 healthy)    │
│                                                      │
│  Zone D: ████████████████████░░░  (10 healthy, 2 offline)
│                           └─ N45, N46: Not responding
│                                                      │
│  Legend: █ Healthy  ▓ Degraded  ░ Offline  □ Maintenance
└─────────────────────────────────────────────────────┘
```

**Key Features**:
- Each square = 1 node
- Patterns reveal systematic issues: "All of Zone D is having problems"
- Color-blind friendly (solid/hatched/empty patterns)
- Hover for node details
- Click to jump to node management

**Use Cases**:
- Quick health scan during incident
- Pattern recognition (correlated failures)
- Capacity planning visualization

---

### 3. Resource Utilization Dashboard

**Purpose**: Aggregate cluster-wide metrics for capacity planning.

```
┌──────────────────────────────────────────────────────┐
│  CPU Usage          Memory Usage       Storage       │
│  ┌───────┐          ┌───────┐          ┌───────┐    │
│  │  62%  │          │  71%  │          │  78%  │    │
│  │ ██████│          │ ███████│          │ ████████│  │
│  │       │          │       │          │ ⚠ 3 >90% │ │
│  │298/480│          │3.4/4.8│          │ 39/50 TB │ │
│  │ cores │          │  TB   │          │          │ │
│  └───────┘          └───────┘          └───────┘    │
│                                                      │
│  Network Traffic (24h)                              │
│  ▂▃▄▅▆▇█▇▆▅▄▃▂▁▂▃▄▅▆▇                              │
│  RX: 2.3 Gb/s  TX: 1.8 Gb/s                         │
│                                                      │
│  Pod Distribution                                    │
│  ████████████████████ 847 running                   │
│  ███ 32 pending                                     │
│  ██ 5 failed                                        │
└──────────────────────────────────────────────────────┘
```

**Key Features**:
- Gauges for quick at-a-glance health
- Sparklines for trends
- Warnings when approaching capacity
- Drill-down to per-node details

---

### 4. Timeline View (Event History)

**Purpose**: Correlate incidents with changes.

```
Now          12h ago         24h ago
 │              │              │
 ├──●───────────┼──────────────┤  N45 offline (2h ago)
 │  └─ Still offline           │
 │              │              │
 ├──────────────●──────────────┤  N23 timeout (12h ago)
 │              └─ Recovered   │
 │              │              │
 ●──────────────┼──────────────┤  5 nodes updated (30m ago)
 └─ Update in progress         │
 │              │              │
 ├──────────────┼───────●──────┤  N12 rebooted (18h ago)
 │              │       └─ Maintenance
 │              │              │
 │              │              ●  N38 added (23h ago)
```

**Key Features**:
- Horizontal timeline with events
- Filter by type: Deployments, Updates, Incidents, Maintenance
- Zoom: 1h/6h/24h/7d/30d views
- Export for incident reports

**Use Cases**:
- Root cause analysis: "N23 timed out right after that update"
- Compliance/audit trail
- Change tracking

---

### 5. Role Distribution Chart

**Purpose**: Show node allocation and capacity.

```
           ╱──────╲
         ╱  Workers ╲
       │   40 nodes   │
       │ (Kubernetes) │
        ╲            ╱
         ╲──── ● ───╱
          │Control:5│
          │Consensus:5│

⚙️  5 Controllers
🧠 5 Consensus Members
📦 40 Workers
⚠️  2 Unassigned (NEW)

Total: 52 nodes
```

**Key Features**:
- Donut/pie chart showing role distribution
- Icons for quick recognition
- Highlight unassigned nodes
- Click segment to filter node list

---

### 6. Log Stream Visualization

**Purpose**: Show activity across subsystems in real-time.

```
root
 ├─ network        ████░░░░  (moderate activity)
 │   ├─ dhcp       █░░░░░░░  (low)
 │   └─ interfaces ███░░░░░  (moderate)
 │
 ├─ role
 │   └─ kubernetes ██████░░  (high activity)
 │       ├─ kubelet    ████████  (very high)
 │       ├─ containerd ████░░░░  (moderate)
 │       └─ cni        ██░░░░░░  (low)
 │
 ├─ cluster         ███░░░░░  (moderate)
 │   ├─ consensus   ████░░░░  (moderate)
 │   └─ heartbeat   █░░░░░░░  (low, periodic)
 │
 └─ storage         ██████░░  (high activity)
```

**Key Features**:
- Activity bars show log volume by subsystem
- Click to filter logs to that DN
- Anomaly detection: "Why is DHCP silent? Network issue?"
- Real-time updates

---

### 7. Service Dependency Graph

**Purpose**: Understand what depends on what for troubleshooting.

```
                 ┌─────────┐
                 │ Network │ ✓
                 └────┬────┘
                      │
        ┌─────────────┼─────────────┐
        │                           │
   ┌────▼────┐                 ┌────▼────┐
   │ Cluster │ ✓               │   TPM   │ ✓
   │Connection                 │Attestation
   └────┬────┘                 └────┬────┘
        │                           │
        └─────────────┬─────────────┘
                      │
                 ┌────▼────┐
                 │  Role   │ ✓
                 │ Server  │
                 └────┬────┘
                      │
        ┌─────────────┼─────────────┐
        │                           │
   ┌────▼────┐                 ┌────▼────┐
   │Consensus│ ✓               │Kubernetes│ ◐
   │ (etcd)  │                 │ (kubelet)│ 5 failed pods
   └─────────┘                 └─────────┘
```

**Key Features**:
- Shows service start-up dependencies
- Health propagates down (network down = everything fails)
- Click service to see logs/details
- Helps identify root cause

---

## UI Component Mockups

### Main Dashboard

```
┌─────────────────────────────────────────────────────────────────┐
│  Monogon Cluster: production.example.com    [User: admin ▾]    │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌─ CLUSTER HEALTH ──────────────────────────────────────────┐  │
│  │  ●  12 healthy    ◐  2 degraded    ○  1 offline          │  │
│  │  ⚠️  2 nodes pending approval         [Review Pending →]  │  │
│  └───────────────────────────────────────────────────────────┘  │
│                                                                  │
│  ┌─ NODES ──────────────────────────────────────────────────┐   │
│  │  [All Nodes ▾] [All Roles ▾] [All States ▾]  🔍 Search   │   │
│  │                                                            │   │
│  │  ID                │ Address   │ State │ Health │ Roles  │   │
│  │  ────────────────────────────────────────────────────────  │   │
│  │  ● metropolis-abc  │ 10.0.1.10 │ UP    │  ✓    │ ⚙️📦   │   │
│  │     [Logs] [Reboot] [⋮]                                   │   │
│  │  ◐ metropolis-def  │ 10.0.1.11 │ UP    │  ⚠️   │ 🧠⚙️    │   │
│  │     [Logs] [Investigate →]                                │   │
│  │  ○ metropolis-ghi  │ 10.0.1.12 │ NEW   │  ?    │ (none) │   │
│  │     [Approve Node →]                                      │   │
│  └───────────────────────────────────────────────────────────┘   │
│                                                                  │
│  [+ Add Node]  [⚙️ Configure Cluster]  [📊 Metrics]             │
└─────────────────────────────────────────────────────────────────┘
```

---

### Node Approval Flow

**Step 1: Discovery**
```
┌─────────────────────────────────────────────────────────┐
│  ⚠️  2 Nodes Awaiting Approval                      [×]  │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  New nodes must be manually approved before joining    │
│  the cluster. Verify their identity before approving.  │
│                                                         │
│  ┌─────────────────────────────────────────────────┐   │
│  │ Node ID: metropolis-jkl012                      │   │
│  │ Public Key: 4a5f3c2b1d9e8f7a...                 │   │
│  │ First seen: 2 minutes ago                       │   │
│  │                                                  │   │
│  │ [Approve →] [Reject] [Details]                  │   │
│  └─────────────────────────────────────────────────┘   │
│                                                         │
│  ┌─────────────────────────────────────────────────┐   │
│  │ Node ID: metropolis-mno345                      │   │
│  │ Public Key: 9e8f7a6b5c4d3e2f...                 │   │
│  │ First seen: 5 minutes ago                       │   │
│  │                                                  │   │
│  │ [Approve →] [Reject] [Details]                  │   │
│  └─────────────────────────────────────────────────┘   │
│                                                         │
│             [Approve All] [Remind Me Later]             │
└─────────────────────────────────────────────────────────┘
```

**Step 2: Verification**
```
┌─────────────────────────────────────────────────────────┐
│  Approve Node: metropolis-jkl012                   [×]  │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  🔐 SECURITY CHECK REQUIRED                             │
│                                                         │
│  Before approving, verify the node's identity by       │
│  checking the information displayed on its physical    │
│  console (or serial connection).                       │
│                                                         │
│  Node Public Key (from cluster):                       │
│  ┌─────────────────────────────────────────────────┐   │
│  │ 4a5f3c2b1d9e8f7a6b5c4d3e2f1a0b9c8d7e6f5a4b3c2d │   │
│  └─────────────────────────────────────────────────┘   │
│                                                         │
│  CA Fingerprint (verify on node console):              │
│  ┌─────────────────────────────────────────────────┐   │
│  │ [________________________________]              │   │
│  └─────────────────────────────────────────────────┘   │
│                                                         │
│  ☐ I have verified this node's identity out-of-band   │
│                                                         │
│  💡 TIP: Walk to the server and check tconsole, or    │
│     connect via serial console to verify the           │
│     CA fingerprint matches.                            │
│                                                         │
│             [Cancel]  [Approve & Add to Cluster]       │
└─────────────────────────────────────────────────────────┘
```

**Step 3: Success & Next Steps**
```
┌─────────────────────────────────────────────────────────┐
│  ✓ Node Approved Successfully                      [×]  │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  Node metropolis-jkl012 has been approved and is now   │
│  part of the cluster.                                  │
│                                                         │
│  Current state: STANDBY                                │
│  Status: Waiting for role assignment                   │
│                                                         │
│  Next steps:                                           │
│  1. Assign one or more roles to this node             │
│  2. Node will transition to UP state                  │
│  3. Services will start based on assigned roles       │
│                                                         │
│  Suggested roles for this node:                       │
│  ☐ Consensus Member (cluster has 5/5 already)         │
│  ☐ Kubernetes Controller (cluster has 5/5 already)    │
│  ☑ Kubernetes Worker (recommended - expand capacity)  │
│                                                         │
│  [Assign Roles Now →]  [Skip for Now]                 │
└─────────────────────────────────────────────────────────┘
```

---

### Node Details View

```
┌─────────────────────────────────────────────────────────────────┐
│  ← Back to Cluster           Node: metropolis-abc123       [⋮]  │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ● Healthy     10.0.1.10     UP     v0.1.2 (build 8a12c4a)     │
│                                                                  │
│  ┌─ OVERVIEW ──────────────────────────────────────────────┐    │
│  │  Uptime: 3 days, 14 hours                               │    │
│  │  Last heartbeat: 2 seconds ago                          │    │
│  │  Roles: ⚙️ Kubernetes Controller  📦 Kubernetes Worker   │    │
│  │                                                          │    │
│  │  Labels:                                                │    │
│  │  • rack: rack-a                                         │    │
│  │  • zone: us-east-1a                                     │    │
│  │  • environment: production                              │    │
│  │                                                          │    │
│  │  [Update OS] [Reboot ▾] [Poweroff] [Edit Labels]       │    │
│  └─────────────────────────────────────────────────────────┘    │
│                                                                  │
│  [Status] [Logs] [Metrics] [Hardware]                           │
│  ──────────────────────────────────────────────────────────────  │
│                                                                  │
│  ┌─ LIVE LOGS ─────────────────────────────────────────────┐    │
│  │  Filter: [All Logs ▾]  🔍 Search  ☐ Auto-scroll  [⏸]   │    │
│  │                                                          │    │
│  │  17:32:45  INFO  root.heartbeat                         │    │
│  │    Sent heartbeat to curator                            │    │
│  │                                                          │    │
│  │  17:32:43  INFO  root.role.kubernetes.kubelet           │    │
│  │    Pod nginx-7f8d9c5b-xj2k4 started successfully       │    │
│  │                                                          │    │
│  │  17:32:38  WARN  root.storage.local                     │    │
│  │    Disk usage at 78% on /data                           │    │
│  │                                                          │    │
│  │  17:32:25  ERROR root.role.kubernetes.kubelet           │    │
│  │    Failed to pull image: connection timeout             │    │
│  │    Retrying in 30 seconds...                            │    │
│  │                                                          │    │
│  │  [Export Logs] [Configure Filters]                      │    │
│  └─────────────────────────────────────────────────────────┘    │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Keyboard Accessibility Patterns

### Global Shortcuts

| Key | Action |
|-----|--------|
| `?` | Show keyboard shortcuts help |
| `/` | Focus search box |
| `Esc` | Close modal / Clear search |
| `g n` | Go to Nodes view |
| `g c` | Go to Cluster settings |
| `g l` | Go to Logs |
| `g m` | Go to Metrics |

### Node List Navigation

| Key | Action |
|-----|--------|
| `j` / `k` | Navigate down / up |
| `Enter` | Open selected node |
| `Space` | Select/deselect (multi-select) |
| `Shift+↓/↑` | Select range |
| `Ctrl+A` | Select all |
| `a` | Approve selected node(s) |
| `r` | Reboot selected node |
| `u` | Update selected node(s) |
| `d` | Delete (with confirmation) |

### Filtering

| Key | Action |
|-----|--------|
| `f` | Focus filter input |
| `Ctrl+F` | Advanced filter (CEL) |
| `Alt+1` | Quick filter: Healthy |
| `Alt+2` | Quick filter: Degraded |
| `Alt+3` | Quick filter: Offline |

### View Switching

| Key | Action |
|-----|--------|
| `v t` | Topology view |
| `v l` | List view |
| `v g` | Grid view |

### Command Palette

**Trigger**: `Ctrl+K` or `Cmd+K`

```
┌───────────────────────────────────────────────────────┐
│  > [reboot node___________________]                   │
├───────────────────────────────────────────────────────┤
│  ACTIONS                                              │
│  ➤ Reboot Node...                                     │
│    Approve Node...                                    │
│    Update Node OS...                                  │
│    Add Role to Node...                                │
│                                                        │
│  NAVIGATION                                           │
│    Go to Node Details...                              │
│    Go to Cluster Configuration                        │
│                                                        │
│  ↑↓ to navigate, Enter to select, Esc to cancel      │
└───────────────────────────────────────────────────────┘
```

**Features**:
- Fuzzy search (type "reboot" finds "Reboot Node")
- Recent actions at top
- Keyboard-only operation

---

### Focus Management

**Visual Indicators**:
```
┌───────────────────────────────────────────────────────┐
│  ╔════════════════════════════════╗  ← Focused       │
│  ║ [Search nodes...]              ║                   │
│  ╚════════════════════════════════╝                   │
│                                                        │
│  ╔════════════════════════════════════════╗           │
│  ║ ● metropolis-abc123  │ UP │ ✓ │ ⚙️📦  ║  ← Focused│
│  ╚════════════════════════════════════════╝           │
│                                                        │
│  ● metropolis-def456  │ UP │ ✓ │ 🧠⚙️                 │
└───────────────────────────────────────────────────────┘
```

**Rules**:
- 3px solid border around focused element
- High contrast (WCAG AAA)
- Never remove outline without replacement
- Skip links for screen readers

---

### Modal Behavior

**Focus Trap**: Tab/Shift+Tab cycles within modal only

```
┌───────────────────────────────────────────────────────┐
│  Reboot Node                                     [×]  │
├───────────────────────────────────────────────────────┤
│  Reboot metropolis-abc123?                           │
│                                                        │
│  ● Normal (through firmware, ~2 min)  ← Radio group  │
│  ○ Kexec (skip firmware, ~30 sec)     ← Focus with ↑↓│
│  ○ Rollback to previous version                      │
│                                                        │
│  [Cancel]  [Reboot Node]  ← Tab cycles between these │
│            └─ Default action (Enter)                 │
└───────────────────────────────────────────────────────┘
```

**Keys**:
- `Esc`: Close modal
- `Enter`: Activate primary action
- Focus returns to trigger element when closed

---

### Screen Reader Support

**Live Regions** (ARIA):
```html
<div aria-live="polite" aria-atomic="true" class="sr-only">
  3 nodes selected
</div>

<div aria-live="assertive" class="sr-only">
  Error: Node update failed - network timeout
</div>
```

**Announcements**:
- "3 nodes selected"
- "Node metropolis-abc123 updated successfully"
- "Warning: Node metropolis-ghi789 heartbeat timeout"
- "Loading nodes... 45 of 100 loaded"

---

## Declarative Configuration System

### YAML-Based Configuration

**File**: `cluster-config.yaml`

```yaml
apiVersion: metropolis.monogon.dev/v1
kind: ClusterConfiguration

metadata:
  name: production
  domain: production.example.com

spec:
  # Cluster-wide settings
  tpmMode: REQUIRED
  storageSecurityPolicy: NEEDS_ENCRYPTION_AND_AUTHENTICATION

  # Control plane nodes (explicit)
  nodes:
    - id: metropolis-abc123
      labels:
        rack: rack-a
        zone: us-east-1a
      roles:
        - ConsensusMember
        - KubernetesController

    - id: metropolis-def456
      labels:
        rack: rack-b
        zone: us-east-1b
      roles:
        - ConsensusMember
        - KubernetesController

  # Worker nodes (selector-based)
  nodeGroups:
    - name: workers-zone-a
      selector:
        matchLabels:
          node-type: worker
          zone: us-east-1a
      roles:
        - KubernetesWorker
      desiredCount: 15  # System maintains this count

    - name: workers-zone-b
      selector:
        matchLabels:
          node-type: worker
          zone: us-east-1b
      roles:
        - KubernetesWorker
      desiredCount: 15

  # OS update policy
  updatePolicy:
    osVersion: "v0.1.3"
    imageRef: "registry.example.com/monogon-os:v0.1.3@sha256:..."
    rolloutStrategy:
      type: RollingUpdate
      maxUnavailable: 2
      activationMode: KEXEC
    maintenanceWindows:
      - days: [Monday, Tuesday, Wednesday, Thursday]
        startTime: "02:00"
        endTime: "04:00"
        timezone: "America/New_York"

  # Auto-approval rules
  nodeApproval:
    autoApprove:
      - selector:
          matchLabels:
            auto-provision: "true"
        maxNodes: 50  # Safety limit
```

---

### Web UI Visual Editor

```
┌─────────────────────────────────────────────────────────────────┐
│  Cluster Configuration                                          │
│  [Visual Editor] [YAML Editor] [Diff View]                      │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  CLUSTER SETTINGS                                                │
│  ├─ Domain: production.example.com                              │
│  ├─ TPM Mode: ● Required ○ Opportunistic ○ Disabled            │
│  └─ Storage: ● Encryption + Auth ○ Encryption ○ Best Effort    │
│                                                                  │
│  NODE ROLE ASSIGNMENTS                          [+ Add Rule]    │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │ Rule 1: Control Plane                               [×] │    │
│  │ ───────────────────────────────────────────────────────  │    │
│  │ Match: rack: rack-a, rack-b, rack-c                     │    │
│  │        node-type: control                               │    │
│  │ Roles: ☑ Consensus  ☑ K8s Controller                    │    │
│  │ Status: 3 nodes matched ✓                               │    │
│  └─────────────────────────────────────────────────────────┘    │
│                                                                  │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │ Rule 2: Workers (Zone A)                            [×] │    │
│  │ ───────────────────────────────────────────────────────  │    │
│  │ Match: node-type: worker, zone: us-east-1a              │    │
│  │ Roles: ☑ K8s Worker                                     │    │
│  │ Desired: [15] nodes                                     │    │
│  │ Status: 12 current ⚠️ 3 short of target                 │    │
│  │         [Auto-provision] [View Matching Nodes]          │    │
│  └─────────────────────────────────────────────────────────┘    │
│                                                                  │
│  ┌─ PREVIEW CHANGES ───────────────────────────────────────┐    │
│  │  + 3 nodes need role assignment (Zone A workers)        │    │
│  │  ~ 2 labels will be updated                             │    │
│  │  ✓ No changes to control plane                          │    │
│  └─────────────────────────────────────────────────────────┘    │
│                                                                  │
│  [Cancel] [Export YAML] [Apply Configuration]                   │
└─────────────────────────────────────────────────────────────────┘
```

---

### Diff View (Current vs. Desired)

```
┌─────────────────────────────────────────────────────────────────┐
│  Configuration Diff                                             │
├─────────────────────────────────────────────────────────────────┤
│  CURRENT STATE              →  DESIRED STATE                    │
│                                                                  │
│  Node: metropolis-abc123                                        │
│  Roles:                                                          │
│    - ConsensusMember            - ConsensusMember               │
│    - KubernetesController       - KubernetesController          │
│                              +  - KubernetesWorker              │
│                                                                  │
│  Node: metropolis-xyz789 (NEW)                                  │
│  Roles:                                                          │
│    (none)                    +  - KubernetesWorker              │
│  Labels:                                                         │
│    (none)                    +  zone: us-east-1a                │
│                              +  node-type: worker               │
│                                                                  │
│  Summary:                                                        │
│  + 3 roles added    - 0 removed    ~ 5 labels updated          │
│                                                                  │
│  [Cancel] [Apply Changes]                                       │
└─────────────────────────────────────────────────────────────────┘
```

---

### Reconciliation Dashboard

Shows system converging desired → actual state:

```
┌─────────────────────────────────────────────────────────────────┐
│  Reconciliation Status                                          │
│  Last sync: 30s ago  │  Next sync: in 30s                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ⏳ IN PROGRESS                                                  │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │  Updating 3 nodes to v0.1.3                             │    │
│  │  ✓ metropolis-abc123 (completed in 2m 15s)             │    │
│  │  ⏳ metropolis-def456 (rebooting... 45s)                │    │
│  │  ⏳ metropolis-ghi789 (waiting in queue)                │    │
│  │  [View Details] [Pause]                                 │    │
│  └─────────────────────────────────────────────────────────┘    │
│                                                                  │
│  ⚠️ DRIFT DETECTED                                               │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │  2 nodes have unexpected configuration                  │    │
│  │  • metropolis-mno345: has extra role (not in config)    │    │
│  │  • metropolis-pqr678: missing required role             │    │
│  │  [Auto-fix] [Ignore] [Update Config]                    │    │
│  └─────────────────────────────────────────────────────────┘    │
│                                                                  │
│  ✓ SYNCHRONIZED                                                  │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │  45 / 48 nodes match desired state                      │    │
│  │  All role assignments correct                           │    │
│  └─────────────────────────────────────────────────────────┘    │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

### GitOps Integration

```
┌─────────────────────────────────────────────────────────────────┐
│  GitOps Configuration                                           │
├─────────────────────────────────────────────────────────────────┤
│  Repository: github.com/acme/monogon-config                     │
│  Branch: main                                                    │
│  Path: clusters/production/config.yaml                          │
│  Last sync: 2 minutes ago                                       │
│                                                                  │
│  ┌─ RECENT COMMITS ───────────────────────────────────────┐     │
│  │  ✓ a1b2c3  Add 3 workers to Zone A  (Jane, 1h ago)    │     │
│  │  ✓ d4e5f6  Update OS to v0.1.3     (John, 3h ago)     │     │
│  │  ⏳ g7h8i9  Enable auto-approval    (Jane, 10m ago)    │     │
│  │            └─ Currently applying...                    │     │
│  └────────────────────────────────────────────────────────┘     │
│                                                                  │
│  Workflow:                                                       │
│  1. Edit config.yaml in Git                                     │
│  2. Create pull request → Review → Merge                        │
│  3. Monogon automatically syncs and applies                     │
│                                                                  │
│  [Configure Repository] [View Sync Log] [Manual Sync Now]      │
└─────────────────────────────────────────────────────────────────┘
```

**Benefits**:
- All changes tracked in version control
- PR review process before changes go live
- `git revert` to rollback
- Audit trail

---

## Responsive Design Considerations

### Mobile View (Monitoring Focus)

```
┌─────────────────────┐
│ ☰  Cluster  👤      │
├─────────────────────┤
│ production.example  │
│                     │
│ ● 12  ◐ 2  ○ 1      │
│                     │
│ ⚠️ 2 pending         │
│   [Review →]        │
├─ Nodes ─────────────┤
│ ┌─────────────────┐ │
│ │ ● metropolis-abc│ │
│ │   10.0.1.10     │ │
│ │   ⚙️📦 Healthy   │ │
│ │   [Details →]   │ │
│ └─────────────────┘ │
│ ┌─────────────────┐ │
│ │ ◐ metropolis-def│ │
│ │   10.0.1.11     │ │
│ │   🧠⚙️ Timeout   │ │
│ │   [Fix Now →]   │ │
│ └─────────────────┘ │
│        [1][2][3]    │
│  [+ Add Node]       │
└─────────────────────┘
```

**Mobile priorities**:
- Health status at top (critical info)
- Card-based layout (easier tap targets)
- Essential actions only
- Progressive disclosure

---

### Tablet View (Hybrid)

```
┌─────────────────────────────────────────────┐
│  ☰  production.example.com        👤 admin │
├─────────────────────────────────────────────┤
│  ● 12 healthy  ◐ 2 degraded  ○ 1 offline   │
│  ⚠️ 2 pending approval     [Review →]       │
├─────────────────────────────────────────────┤
│  [Table view with 2-3 columns visible]     │
│  Swipe left/right for more columns         │
└─────────────────────────────────────────────┘
```

---

## Design Principles

### 1. Progressive Disclosure

Don't overwhelm users with everything at once:
- **Level 1**: High-level health (green/yellow/red)
- **Level 2**: Summary stats (12 healthy, 2 degraded)
- **Level 3**: Node list with key info
- **Level 4**: Detailed node view
- **Level 5**: Raw logs and metrics

### 2. Safe by Default

Make dangerous operations hard to do accidentally:
- Delete requires typing node ID to confirm
- Bulk operations show preview before applying
- Reboot shows downtime estimate
- Update shows diff before applying

### 3. Declarative Thinking

Help users understand desired vs. actual state:
- Show "Current: 12 nodes, Desired: 15 nodes"
- Highlight drift: "This node has unexpected config"
- Preview changes before applying
- Show reconciliation progress

### 4. Keyboard + Mouse Parity

Every action must be achievable via:
- Keyboard only (accessibility)
- Mouse only (casual users)
- Touch only (mobile)

### 5. Scalability

Design for 5 nodes, test with 500:
- Pagination from day 1
- Virtualized lists for large datasets
- Aggregate views (don't list all 500)
- Streaming APIs (don't load all at once)

### 6. Transparency

Show what the system is doing:
- "Updating node... 45 seconds elapsed"
- "Waiting for node to reboot... checking every 10s"
- "3 of 5 nodes updated, 2 in queue"

### 7. Context Preservation

Don't make users lose their place:
- Maintain scroll position after actions
- Remember filter/sort preferences
- Preserve search query in URL
- Breadcrumbs for deep navigation

---

## Implementation Priorities

### Phase 1: MVP (Weeks 1-4)
- [ ] Main dashboard with node list
- [ ] Node details view
- [ ] Node approval workflow
- [ ] Basic filtering/search
- [ ] Keyboard shortcuts (?, /, Esc, j/k)

### Phase 2: Essential Features (Weeks 5-8)
- [ ] Cluster topology map
- [ ] Log viewer with streaming
- [ ] Resource gauges
- [ ] Multi-select and bulk operations
- [ ] Command palette (Ctrl+K)

### Phase 3: Power User Features (Weeks 9-12)
- [ ] Declarative config editor
- [ ] Diff view
- [ ] Timeline view
- [ ] Advanced filtering (CEL expressions)
- [ ] Export/import configurations

### Phase 4: Polish (Weeks 13-16)
- [ ] Mobile responsive design
- [ ] Dark mode
- [ ] Accessibility audit (WCAG 2.1 AA)
- [ ] Performance optimization (500+ nodes)
- [ ] User onboarding tour

---

## Design System

### Color Palette

**Status Colors**:
- Healthy: `#10B981` (green)
- Degraded: `#F59E0B` (amber)
- Offline: `#6B7280` (gray)
- Critical: `#EF4444` (red)
- Info: `#3B82F6` (blue)

**Role Icons**:
- 🧠 Consensus Member
- ⚙️ Kubernetes Controller
- 📦 Kubernetes Worker

**State Pills**:
- NEW: Gray
- STANDBY: Blue
- UP: Green
- DECOMMISSIONING: Orange
- DECOMMISSIONED: Red

### Typography

- **Headings**: Inter or System UI
- **Body**: Inter or System UI
- **Monospace**: JetBrains Mono or SF Mono (logs, node IDs, keys)

### Component Library

Build reusable components:
- NodeCard
- NodeTable
- StatusIndicator
- RoleBadge
- LogViewer
- CommandPalette
- Modal/Dialog
- FilterBar
- Breadcrumbs

---

## Next Steps

1. **Validate designs**: Show mockups to platform engineers for feedback
2. **Build prototype**: Interactive Figma prototype or HTML/CSS demo
3. **Test with users**: Watch 3-5 operators use prototype
4. **Iterate**: Refine based on feedback
5. **Implement**: Start with Phase 1 MVP

---

## Resources

- **Inspiration**: Kubernetes Dashboard, Rancher UI, Grafana, Datadog
- **Component Libraries**: Tailwind UI, shadcn/ui, Chakra UI
- **Visualization**: D3.js, Cytoscape.js, Recharts
- **Accessibility**: ARIA Authoring Practices Guide (APG)

---

**Document Status**: Initial exploration (2024-12-09)
**Author**: Personal UX research for future role at Monogon
**Next Review**: After stakeholder feedback
