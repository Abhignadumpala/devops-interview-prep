# Day 51 - Karpenter: Fast, Cheap Node Autoscaling on EKS

> **In short:** **Karpenter** is a node autoscaler for Kubernetes. When pods are stuck in **Pending** because no node has room, Karpenter reads what those pods need (CPU, memory, GPU, zone, taints) and **launches the right-sized, cheapest EC2 instance directly**, usually in under a minute. When load drops, it **removes or replaces underused nodes** to save money. No node groups or launch templates to manage.

## About this topic

| Part | Topic | What you learn |
|---|---|---|
| **Part 1: Concepts** | What Karpenter is, core objects (NodePool, EC2NodeClass), consolidation, drift, disruption budgets, how the scale-up / scale-down cycle works | How Karpenter thinks about nodes |
| **Part 2: Setup** | Prerequisites, installation, NodePool config, EC2NodeClass | *(coming later)* |
| **Part 3: Production** | Cost strategies, disruption/drift, monitoring, troubleshooting, real use cases, cheat sheet | *(coming later)* |

## Table of Contents

**Part 1: Concepts**
1. [What is Karpenter?](#1-what-is-karpenter)
2. [Core concepts (must know before setup)](#2-core-concepts-must-know-before-setup)
3. [NodePool](#3-nodepool)
4. [EC2NodeClass](#4-ec2nodeclass)
5. [Provisioner (old name)](#5-provisioner-old-name)
6. [Consolidation](#6-consolidation)
7. [Drift detection](#7-drift-detection)
8. [Disruption budget](#8-disruption-budget)
9. [Karpenter vs Cluster Autoscaler (key insight)](#9-karpenter-vs-cluster-autoscaler-key-insight)
10. [How Karpenter works: the 60-second cycle](#10-how-karpenter-works-the-60-second-cycle)
11. [Interview Questions](#11-interview-questions)

**Part 2 & 3:** *to be added*

---

# Part 1: Concepts

## 1. What is Karpenter?

**Karpenter** is an open-source Kubernetes **node autoscaler**, built by AWS and now part of the Kubernetes project (SIG Autoscaling). It watches for **Pending pods** that can't be scheduled due to lack of capacity and **immediately launches the exact EC2 instance** that fits them.

- **Pod-driven:** it looks at real pod requests (CPU, memory, GPU, tolerations, node selectors), not at a fixed node group size.
- **Talks to EC2 directly:** no Auto Scaling Groups, no launch templates, no warm pools.
- **Picks the cheapest fit:** from many instance types it chooses the cheapest one that satisfies the pods, and a new node is ready in about **30–60 seconds**.

**Analogy:** Karpenter is a **smart purchasing agent inside your cluster**. Every time the scheduler says *"no space for this pod"*, the agent reads the pod's shopping list (CPU, memory, GPU), goes straight to the AWS shop (EC2 API), and buys the cheapest machine that fits.

```
                 ┌────────────────────────┐
  New pod ─────► │  kube-scheduler        │── "no node has room" ──► Pod = Pending
                 └────────────────────────┘                              │
                                                                         ▼
                                                              ┌──────────────────┐
                                                              │    Karpenter     │
                                                              │ reads pod needs  │
                                                              └────────┬─────────┘
                                                                       │ EC2 API (direct)
                                                                       ▼
                                                              ┌──────────────────┐
                                                              │ New EC2 node     │
                                                              │ (cheapest fit)   │
                                                              └────────┬─────────┘
                                                                       │ joins cluster
                                                                       ▼
                                                               Pod scheduled ✅
```

| | Lab | Production |
|---|---|---|
| Instance choice | 1–2 small families (t3, t3a) | Wide list of families + Spot + On-Demand |
| Nodes | Few, short-lived | Hundreds, constantly right-sized |
| Goal | See Pending → node → Running | Lower bill + faster scaling |

**One-liner:** *Karpenter watches Pending pods and launches the cheapest right-sized EC2 node directly, in about a minute.*

---

## 2. Core concepts (must know before setup)

| Concept | What it is | Analogy |
|---|---|---|
| **NodePool** | Policy: which instance types are allowed, labels/taints for nodes, limits, when to consolidate | Fleet hiring policy |
| **EC2NodeClass** | AWS details: AMI, subnets, security groups, IAM role / instance profile, user-data | Node blueprint / template |
| **Provisioner** *(old)* | Old object, replaced by NodePool from **v0.32+** | Deprecated name |
| **Consolidation** | Keeps checking if pods can be packed onto fewer/cheaper nodes, then removes extra nodes | Bin-packing optimizer |
| **Drift detection** | When NodePool / EC2NodeClass changes, old nodes are replaced automatically | Auto rolling update |
| **Disruption budget** | Limits how many nodes Karpenter may remove at one time | Maintenance window policy |

```
   NodePool  ("WHAT kind of nodes, and the rules")
      │   nodeClassRef
      ▼
   EC2NodeClass  ("HOW to build it on AWS")
      │
      ▼
   NodeClaim  →  EC2 instance  →  Kubernetes Node
```

---

## 3. NodePool

**NodePool** is a Karpenter custom resource that sets the **rules for the nodes Karpenter may create**: allowed instance types, capacity type (Spot / On-Demand), labels, taints, CPU/memory limits and disruption settings.

- **Requirements:** e.g. only `c`, `m`, `r` families, only `amd64`, Spot or On-Demand.
- **Limits:** a ceiling like `cpu: 1000` so a bug can't launch unlimited nodes.
- **Disruption:** consolidation policy and budgets live here too.

**Analogy:** the company's **hiring policy**: "we only hire these job roles, max 50 people, and we let people go when there's no work."

```yaml
# example only
apiVersion: karpenter.sh/v1
kind: NodePool
metadata:
  name: default
spec:
  template:
    spec:
      requirements:
        - key: karpenter.sh/capacity-type
          operator: In
          values: ["spot", "on-demand"]
        - key: karpenter.k8s.aws/instance-category
          operator: In
          values: ["c", "m", "r"]
      nodeClassRef:
        group: karpenter.k8s.aws
        kind: EC2NodeClass
        name: default
  limits:
    cpu: 1000
  disruption:
    consolidationPolicy: WhenEmptyOrUnderutilized
    consolidateAfter: 1m
```

**One-liner:** *NodePool = what nodes Karpenter is allowed to create and when it may remove them.*

---

## 4. EC2NodeClass

**EC2NodeClass** holds the **AWS-specific settings** for nodes: which AMI, which subnets and security groups (found by tags), which IAM role, disk size and user-data.

- **AMI:** e.g. Amazon Linux 2023 (`al2023@latest`) or Bottlerocket.
- **Discovery by tags:** subnets and SGs tagged `karpenter.sh/discovery: <cluster-name>`.
- **IAM role:** the node role that lets the EC2 join the cluster.

**Analogy:** the **blueprint** a builder follows: which base image, which land (subnet), which fence (SG), which ID badge (IAM role).

```yaml
# example only
apiVersion: karpenter.k8s.aws/v1
kind: EC2NodeClass
metadata:
  name: default
spec:
  amiSelectorTerms:
    - alias: al2023@latest
  role: KarpenterNodeRole-my-cluster
  subnetSelectorTerms:
    - tags:
        karpenter.sh/discovery: my-cluster
  securityGroupSelectorTerms:
    - tags:
        karpenter.sh/discovery: my-cluster
```

**One-liner:** *EC2NodeClass = how to build the node on AWS (AMI, subnets, SGs, IAM role).*

---

## 5. Provisioner (old name)

**Provisioner** was the original Karpenter object for node rules. From **v0.32+** it was split into **NodePool** (rules) + **EC2NodeClass** (AWS config, earlier called `AWSNodeTemplate`).

| Old (before v0.32) | New (v0.32+ / v1) |
|---|---|
| `Provisioner` | `NodePool` |
| `AWSNodeTemplate` | `EC2NodeClass` |
| `Machine` | `NodeClaim` |

**One-liner:** *If you see `Provisioner` in a blog, it's old docs; today it's NodePool + EC2NodeClass.*

---

## 6. Consolidation

**Consolidation** is Karpenter constantly checking whether running pods could fit on **fewer or cheaper nodes**. If yes, it moves pods and **terminates the extra nodes**.

- **Delete:** a node is empty or its pods fit elsewhere → remove it.
- **Replace:** several big nodes can become one cheaper node → swap.
- **Policies:** `WhenEmpty` (only remove empty nodes) or `WhenEmptyOrUnderutilized` (also repack busy ones).

**Analogy:** **packing a moving truck better**: 3 half-empty boxes become 1 full box, and you return the 2 empty boxes.

```
Before:                                After consolidation:
┌────────┐ ┌────────┐ ┌────────┐      ┌────────┐
│ pod A  │ │ pod B  │ │ pod C  │      │ pod A  │
│ 30%    │ │ 25%    │ │ 20%    │ ───► │ pod B  │   2 nodes terminated
└────────┘ └────────┘ └────────┘      │ pod C  │   = 💰 saved
                                      └────────┘
```

**One-liner:** *Consolidation = bin-packing pods onto fewer/cheaper nodes and deleting the rest.*

---

## 7. Drift detection

**Drift** means a running node no longer matches its NodePool or EC2NodeClass (e.g. you changed the AMI or a label). Karpenter **marks those nodes as drifted and replaces them** one by one.

- **Triggers:** new AMI, changed subnets/SGs, changed requirements, labels or taints.
- **Rolling:** new node comes up, old one is cordoned + drained, then deleted.
- **No manual drain:** patching an AMI across the fleet becomes automatic.

**Analogy:** a **car recall**: the factory updates the design, and every old car is swapped for the new model automatically.

```
EC2NodeClass AMI: v1  ──change──►  v2
   node-1 (v1)  → drifted → new node (v2) up → old drained → deleted
   node-2 (v1)  → drifted → ... same, one at a time
```

**One-liner:** *Drift = node no longer matches its spec, so Karpenter replaces it automatically.*

---

## 8. Disruption budget

**Disruption budget** limits **how many nodes Karpenter can disrupt at once** (by consolidation, drift or empty-node cleanup), and optionally **when** (a schedule).

- **Number or %:** e.g. `nodes: "10%"` or `nodes: "2"`.
- **Schedule:** e.g. block all disruption during business hours.
- **Different from PDB:** a PodDisruptionBudget protects **pods**; Karpenter's budget limits **nodes**. Both are respected.

**Analogy:** a **maintenance window policy**: "only 1 out of 10 servers can be under repair at a time, and never on Monday morning."

```yaml
# example only (inside NodePool spec)
disruption:
  budgets:
    - nodes: "10%"
    - nodes: "0"
      schedule: "0 9 * * mon-fri"   # 9 AM weekdays
      duration: 8h                   # no disruption during work hours
```

**One-liner:** *Disruption budget = cap on how many nodes Karpenter can remove at once, and when.*

---

## 9. Karpenter vs Cluster Autoscaler (key insight)

**Cluster Autoscaler (CA)** is the older Kubernetes node autoscaler. It scales **predefined node groups (ASGs)** up or down. **Karpenter** skips node groups entirely and calls the **EC2 API directly**, choosing the best-fit instance for the pending pods. This is why most production EKS clusters have moved to Karpenter.

- **Middleman removed:** CA → ASG → EC2. Karpenter → EC2. Fewer hops = faster nodes.
- **Instance choice:** CA uses the fixed type of each node group. Karpenter gets a family list and picks the best fit per pod.
- **Cost:** Karpenter repacks pods and swaps nodes for cheaper ones (consolidation). CA can only remove empty or underused nodes from its groups.

**Analogy:** CA is a **taxi company with fixed car sizes**: you need a van, but only sedans are in this group, so you wait for the van group to grow. Karpenter is **Uber**: it looks at how many people you have and sends exactly the right car in a minute.

```
Cluster Autoscaler (old way):
  Pending pod → CA → raise ASG desired count → ASG → launch template → EC2 (fixed type)   ⏱ ~3–5 min

Karpenter (new way):
  Pending pod → Karpenter → EC2 API → EC2 (best-fit type)                                ⏱ ~30–60 s
```

| Point | Cluster Autoscaler (old way) | Karpenter (new way) |
|---|---|---|
| **Node groups** | Works only with predefined node groups (ASGs) | No node groups, calls EC2 API directly |
| **Instance type** | You pre-select one type (or a few) per group | You give a family list; Karpenter picks the best fit |
| **Scale-up time** | Slow, about **3–5 min** | Fast, about **30–60 s** |
| **Different workloads** | Need many node groups (CPU, memory, GPU, Spot…) | One NodePool can serve most workloads |
| **Bin-packing / cost** | Only removes underused nodes; can't swap to a cheaper type | Consolidation + bin-packing built in (delete or replace with cheaper) |
| **Spot** | Through ASG mixed-instance policies (extra setup per group) | Native: Spot + On-Demand in one NodePool, falls back automatically |
| **Where config lives** | Spread across launch templates, ASGs, node group settings | Two Kubernetes CRDs: **NodePool** + **EC2NodeClass** |
| **Cloud support** | Many clouds (AWS, GCP, Azure…) | AWS (EKS) mainly; Azure (AKS) provider also exists |

> **Note:** scale-up times are typical numbers from the class guide, not measured by me. The guide also says "Native Savings Plans" for Karpenter; really, Savings Plans are a billing discount that applies to any EC2 automatically. Karpenter just lets you mix On-Demand + Spot (and reserved capacity) in one NodePool.

### When to choose which

| Choose **Karpenter** when | Stay with **Cluster Autoscaler** when |
|---|---|
| You're on EKS and want faster scaling | You run on a cloud Karpenter doesn't support |
| Workloads have very different sizes (small APIs, big batch, GPU) | Your fleet is small and steady, fixed node groups are fine |
| You want Spot + automatic cost savings | Your team/compliance requires fixed, approved instance types only |

**One-liner:** *CA resizes fixed node groups (slow, one type per group); Karpenter skips node groups and launches the cheapest right-sized EC2 directly (fast, many types, built-in consolidation).*

---

## 10. How Karpenter works: the 60-second cycle

**Scale up**

```
┌──────────────┐   ┌─────────────┐   ┌──────────────┐   ┌──────────────┐   ┌──────────────┐   ┌──────────────┐
│ Pod becomes  │ → │ Karpenter   │ → │ Evaluates    │ → │ Selects      │ → │ Node joins   │ → │ Pod scheduled│
│ Pending      │   │ sees event  │   │ pod needs    │   │ cheapest EC2 │   │ cluster ~60s │   │ & running ✅ │
└──────────────┘   └─────────────┘   └──────────────┘   └──────────────┘   └──────────────┘   └──────────────┘
```

**Scale down**

```
┌──────────────┐   ┌──────────────────┐   ┌──────────────────┐   ┌──────────────────┐
│ Workload     │ → │ Karpenter finds  │ → │ Cordons + drains │ → │ EC2 terminated   │
│ scales down  │   │ underused nodes  │   │ node gracefully  │   │ 💰 cost saved    │
└──────────────┘   └──────────────────┘   └──────────────────┘   └──────────────────┘
```

| Step | What happens |
|---|---|
| 1 | Scheduler can't place a pod → `Pending` |
| 2 | Karpenter watches for unschedulable pods |
| 3 | Adds up their CPU / memory / GPU / zone / taint needs |
| 4 | Picks the cheapest instance type that fits (from NodePool rules) |
| 5 | Launches EC2 via NodeClaim, node joins in ~60s |
| 6 | Pod is scheduled; later, consolidation removes nodes that are no longer needed |

**One-liner:** *Pending → Karpenter → cheapest EC2 → Running; and when load drops, cordon → drain → terminate.*

---

## 11. Interview Questions

### ⭐ Very Important

*(add class questions here)*

### Other Questions

**Q1. What is Karpenter?**
An open-source Kubernetes node autoscaler. It watches for Pending pods, works out what they need, and launches the cheapest fitting EC2 instance directly via the EC2 API, usually in under a minute.

**Q2. Karpenter vs Cluster Autoscaler?**
CA only scales predefined node groups (ASGs) with a fixed instance type per group, so scale-up takes minutes and you need many groups for different workloads. Karpenter skips node groups, calls the EC2 API directly, picks the best-fit type from a family list in ~30–60 s, supports Spot + On-Demand in one NodePool, and has consolidation built in. All its config lives in two CRDs: NodePool + EC2NodeClass.

**Q2b. Why did most production EKS clusters move to Karpenter?**
Faster scaling, fewer node groups to manage, and lower cost from bin-packing, consolidation and easy Spot use.

**Q3. What is a NodePool vs an EC2NodeClass?**
NodePool = rules (allowed instance types, Spot/On-Demand, labels, taints, limits, disruption). EC2NodeClass = AWS build details (AMI, subnets, security groups, IAM role, user-data). A NodePool points to an EC2NodeClass via `nodeClassRef`.

**Q4. What happened to the Provisioner?**
It was replaced in v0.32+ by NodePool (and AWSNodeTemplate by EC2NodeClass). Provisioner only appears in older docs.

**Q5. What is consolidation?**
Karpenter keeps checking if pods can fit on fewer or cheaper nodes. If yes, it drains and deletes or replaces nodes. Policies: `WhenEmpty` or `WhenEmptyOrUnderutilized`.

**Q6. What is drift?**
When a node no longer matches its NodePool/EC2NodeClass (e.g. new AMI). Karpenter marks it drifted and replaces it with a rolling cordon → drain → delete, no manual work.

**Q7. Disruption budget vs PodDisruptionBudget?**
Karpenter's disruption budget limits how many **nodes** can be disrupted at once (and when). A PDB limits how many **pods** of an app can be down. Karpenter respects both.

**Q8. How do you stop Karpenter from launching unlimited nodes?**
Set `spec.limits` (e.g. `cpu: 1000`, `memory: 4000Gi`) on the NodePool.

**Q9. Walk me through a scale-up.**
Pod Pending → Karpenter sees it → evaluates CPU/memory/GPU/taints → picks cheapest instance allowed by NodePool → creates NodeClaim → EC2 launches and joins (~60s) → pod scheduled.
