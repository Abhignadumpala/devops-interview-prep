# Day 51 - Karpenter: Fast, Cheap Node Autoscaling on EKS

> **In short:** **Karpenter** is a node autoscaler for Kubernetes. When pods are stuck in **Pending** because no node has room, Karpenter reads what those pods need (CPU, memory, GPU, zone, taints) and **launches the right-sized, cheapest EC2 instance directly**, usually in under a minute. When load drops, it **removes or replaces underused nodes** to save money. No node groups or launch templates to manage.

## About this topic

| Part | Topic | What you learn |
|---|---|---|
| **Part 1: Concepts** | What Karpenter is, core objects (NodePool, EC2NodeClass), consolidation, drift, disruption budgets, how the scale-up / scale-down cycle works | How Karpenter thinks about nodes |
| **Part 2: Setup** | Install tools, connect kubectl, verify cluster + OIDC, tag subnets/SG, node role, controller role, SQS + EventBridge, aws-auth, Helm *(Helm, NodePool, EC2NodeClass coming later)* | Everything AWS needs before Karpenter can launch a node |
| **Part 3: Production** | 5 cost cutting strategies (Spot mix, Graviton, consolidation, VPA right-sizing, pools by priority), how to implement them, real use cases + KEDA *(disruption/drift, monitoring, cheat sheet coming later)* | How Karpenter cuts the EC2 bill |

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

**Part 2: Setup**

11. [Setup overview](#11-setup-overview)
12. [Prerequisite tools](#12-prerequisite-tools)
13. [Set environment variables](#13-set-environment-variables)
14. [Create the cluster and connect kubectl](#14-create-the-cluster-and-connect-kubectl)
15. [Verify the cluster](#15-verify-the-cluster)
16. [Create the OIDC provider (if missing)](#16-create-the-oidc-provider-if-missing)
17. [Tag subnets and security groups](#17-tag-subnets-and-security-groups)
18. [Step 1: Create the Karpenter node IAM role](#18-step-1-create-the-karpenter-node-iam-role)
19. [Step 2: Create the Karpenter controller IAM role (IRSA)](#19-step-2-create-the-karpenter-controller-iam-role-irsa)
20. [Step 3: Create the SQS queue for Spot interruptions](#20-step-3-create-the-sqs-queue-for-spot-interruptions)
21. [Step 4: Create the EventBridge rules](#21-step-4-create-the-eventbridge-rules)
22. [Step 5: Let the node role join the cluster (aws-auth)](#22-step-5-let-the-node-role-join-the-cluster-aws-auth)
23. [Step 6: Install Karpenter with Helm](#23-step-6-install-karpenter-with-helm) *(coming later)*

**Part 3: Production**

24. [Cost cutting strategies: the big picture](#24-cost-cutting-strategies-the-big-picture)
25. [Strategy 1: Spot + On-Demand mix](#25-strategy-1-spot--on-demand-mix)
26. [Strategy 2: Graviton (ARM) first](#26-strategy-2-graviton-arm-first)
27. [Strategy 3: Aggressive consolidation](#27-strategy-3-aggressive-consolidation)
28. [Strategy 4: Right-size pods with VPA](#28-strategy-4-right-size-pods-with-vpa)
29. [Strategy 5: Separate NodePools by priority](#29-strategy-5-separate-nodepools-by-priority)
30. [How to implement: step by step](#30-how-to-implement-step-by-step)
31. [Real production use cases](#31-real-production-use-cases)
32. [Interview Questions](#32-interview-questions)

Errors and fixes: [TROUBLESHOOTING.md](TROUBLESHOOTING.md)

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

> **⭐ From class: the 2 major differences**
> 1. **Speed + cost:** Karpenter provisions nodes very fast (**30–60 s**) and saves cost (consolidation, Spot, removing idle nodes).
> 2. **Right size:** Cluster Autoscaler uses a **fixed instance type** per node group. Karpenter looks at the load and picks the **correct size EC2** for it.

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

# Part 2: Setup

## 11. Setup overview

Before Helm installs Karpenter, AWS needs a few things ready: tools on your machine, a working EKS cluster, two IAM roles, tags so Karpenter can find subnets/SGs, and an SQS queue for Spot interruption warnings.

```
 Your machine / jump server              AWS account
 ┌──────────────────────┐      ┌─────────────────────────────────────────────┐
 │ aws cli  kubectl     │      │  EKS cluster (+1 managed node group)        │
 │ eksctl   helm   jq   │ ───► │  OIDC provider        (for IRSA)            │
 └──────────────────────┘      │  KarpenterNodeRole    (EC2 node "passport") │
                               │  KarpenterControllerRole (Karpenter pod)    │
                               │  Tags: karpenter.sh/discovery on subnets+SG │
                               │  SQS queue + EventBridge rules (Spot alerts)│
                               │  aws-auth / access entry (node may join)    │
                               └─────────────────────────────────────────────┘
```

| Step | What we do | Why |
|---|---|---|
| Prereqs | Install tools, connect kubectl, set variables | Every later command uses them |
| Verify | Cluster ACTIVE, nodes Ready, OIDC exists | Karpenter needs IRSA + a node to run on |
| Tags | `karpenter.sh/discovery` on subnets + SG | Karpenter finds where to launch nodes |
| Step 1 | Node IAM role | New EC2s can join the cluster |
| Step 2 | Controller IAM role (IRSA) | Karpenter pod can call EC2 APIs |
| Step 3–4 | SQS queue + EventBridge rules | Drain nodes before Spot takes them back |
| Step 5 | aws-auth mapping | EKS lets the node role join |
| Step 6 | Helm install | *(coming later)* |

---

## 12. Prerequisite tools

| Tool | Version | What it's for |
|---|---|---|
| **AWS CLI** | v2.x | Talk to AWS (IAM, EC2, SQS, EKS) |
| **kubectl** | ≥ 1.28, within 1 minor of the cluster | Talk to Kubernetes |
| **eksctl** | ≥ 0.180 | Create cluster, OIDC provider, aws-auth mapping |
| **Helm** | v3.x | Install the Karpenter chart |
| **jq** | any | Read/build JSON in scripts |

> Commands below are for a Linux (Amazon Linux) jump server as root, like in class. On a Mac, use `brew install awscli kubectl eksctl helm jq`. Note: the old `brew tap weaveworks/tap` is outdated; eksctl now lives at `eksctl-io/eksctl`.

**AWS CLI**

Download the AWS CLI v2 installer.

```bash
curl -sSL "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o awscliv2.zip
```

Unzip and install it (skip if `aws --version` already shows v2).

```bash
unzip -q awscliv2.zip && ./aws/install
```

Check that AWS CLI works and your credentials are set.

```bash
aws sts get-caller-identity
```

**kubectl**

Download the latest stable kubectl binary.

```bash
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
```

Install it into your PATH.

```bash
install -m 0755 kubectl /usr/local/bin/kubectl
```

Confirm the kubectl version.

```bash
kubectl version --client
```

**eksctl**

Download the latest eksctl release.

```bash
curl -sLO "https://github.com/eksctl-io/eksctl/releases/latest/download/eksctl_Linux_amd64.tar.gz"
```

Extract it and move it into your PATH.

```bash
tar -xzf eksctl_Linux_amd64.tar.gz -C /tmp && mv /tmp/eksctl /usr/local/bin/
```

Confirm the eksctl version.

```bash
eksctl version
```

**Helm**

Download the Helm 3 install script.

```bash
curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3
```

Run the script to install Helm.

```bash
chmod 700 get_helm.sh && ./get_helm.sh
```

Confirm the Helm version (class got `v3.22.2`; the "could not find git" warning is fine, git is only needed for Helm plugins).

```bash
helm version
```

**jq**

Install jq.

```bash
yum install -y jq
```

---

## 13. Set environment variables

Every command after this uses these variables, so set them once in the same terminal (if you open a new terminal, set them again).

Set the cluster name and region (class used `raham-cluster-1` in `ap-southeast-1`; use your own).

```bash
export CLUSTER_NAME="karpenter-demo"
export AWS_REGION="ap-southeast-1"
```

Get your AWS account ID automatically.

```bash
export AWS_ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
```

Set the Karpenter version and namespace (class used `1.15.3`; check the latest at github.com/aws/karpenter-provider-aws/releases).

```bash
export KARPENTER_VERSION="1.15.3"
export KARPENTER_NAMESPACE="kube-system"
```

---

## 14. Create the cluster and connect kubectl

**EKS cluster requirements for Karpenter**

| Requirement | Why |
|---|---|
| Supported EKS version (check the Karpenter compatibility table for your version) | Karpenter v1.x needs a recent Kubernetes |
| At least **1 managed node group** (or Fargate) | Karpenter's own pod needs somewhere to run; it can't launch its own first node |
| **OIDC provider** enabled | Needed for IRSA (controller role) |
| Subnets + SG tagged `karpenter.sh/discovery: <cluster-name>` | Karpenter finds them by tag |

If you don't have a cluster yet, create one with eksctl (2 small nodes for Karpenter itself, OIDC on). This takes about 15–20 minutes.

```bash
eksctl create cluster --name "${CLUSTER_NAME}" --region "${AWS_REGION}" \
  --managed --nodegroup-name system-ng --node-type t3.medium --nodes 2 --with-oidc
```

Write the cluster's connection details into `~/.kube/config` so kubectl talks to it.

```bash
aws eks update-kubeconfig --name "${CLUSTER_NAME}" --region "${AWS_REGION}"
```

**`update-kubeconfig` in one line:** it adds the cluster endpoint, CA certificate and an `aws eks get-token` login command to your kubeconfig, and sets it as the current context.

---

## 15. Verify the cluster

Check that the cluster status is `ACTIVE`.

```bash
aws eks describe-cluster --name "${CLUSTER_NAME}" --region "${AWS_REGION}" \
  --query "cluster.status" --output text
```

List the nodes; you should see at least 1 `Ready` node from your managed node group.

```bash
kubectl get nodes
```

Check whether the cluster's OIDC provider exists in IAM (it should print an ARN; empty means create it in the next section).

```bash
aws iam list-open-id-connect-providers | grep $(aws eks describe-cluster \
  --name "${CLUSTER_NAME}" --query "cluster.identity.oidc.issuer" \
  --output text | cut -d'/' -f5)
```

---

## 16. Create the OIDC provider (if missing)

**OIDC provider** lets IAM trust tokens from the cluster, so a Kubernetes service account (Karpenter's) can assume an IAM role (**IRSA**). Skip this if the check above printed an ARN or you used `--with-oidc`.

Create and link the OIDC provider for the cluster.

```bash
eksctl utils associate-iam-oidc-provider --cluster "${CLUSTER_NAME}" \
  --region "${AWS_REGION}" --approve
```

---

## 17. Tag subnets and security groups

Karpenter doesn't take subnet or SG IDs. It **finds them by tag**: `karpenter.sh/discovery = <cluster-name>`. **No tags = no nodes provisioned.**

Get the subnets your existing node group uses (these are the subnets Karpenter nodes should use too).

```bash
NODEGROUP=$(aws eks list-nodegroups --cluster-name "${CLUSTER_NAME}" \
  --query 'nodegroups[0]' --output text)
SUBNET_IDS=$(aws eks describe-nodegroup --cluster-name "${CLUSTER_NAME}" \
  --nodegroup-name "${NODEGROUP}" --query 'nodegroup.subnets' --output text)
```

Tag each subnet with the discovery tag.

```bash
for SUBNET_ID in $SUBNET_IDS; do
  aws ec2 create-tags --resources "${SUBNET_ID}" \
    --tags "Key=karpenter.sh/discovery,Value=${CLUSTER_NAME}"
  echo "Tagged subnet: ${SUBNET_ID}"
done
```

Get the cluster security group ID.

```bash
SG_ID=$(aws eks describe-cluster --name "${CLUSTER_NAME}" \
  --query "cluster.resourcesVpcConfig.clusterSecurityGroupId" --output text)
```

Tag the security group with the same discovery tag.

```bash
aws ec2 create-tags --resources "${SG_ID}" \
  --tags "Key=karpenter.sh/discovery,Value=${CLUSTER_NAME}"
```

> **Prod:** tag only **private** subnets, so Karpenter nodes never get public IPs.

---

## 18. Step 1: Create the Karpenter node IAM role

Every EC2 Karpenter launches needs an **IAM role** (via an instance profile) at launch time. Without it, the node can't authenticate to EKS, can't pull images from ECR, and can't register itself. It's the **EC2's passport**.

| Policy | Why it's needed |
|---|---|
| `AmazonEKSWorkerNodePolicy` | Node can connect to the EKS API; without it, the node can't join |
| `AmazonEKS_CNI_Policy` | VPC CNI (`aws-node`) can give pods IPs; without it, pods get no network |
| `AmazonEC2ContainerRegistryReadOnly` | kubelet can pull images from ECR; without it, image pulls fail with auth errors |
| `AmazonSSMManagedInstanceCore` | Shell into nodes with SSM Session Manager (no SSH/bastion); also used for SSM AMI lookups |

Write the trust policy that lets EC2 instances use this role.

```bash
cat > /tmp/node-trust-policy.json <<'JSON'
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Service": "ec2.amazonaws.com" },
    "Action": "sts:AssumeRole"
  }]
}
JSON
```

Create the node role.

```bash
aws iam create-role --role-name "KarpenterNodeRole-${CLUSTER_NAME}" \
  --assume-role-policy-document file:///tmp/node-trust-policy.json
```

Attach the 4 managed policies to the role.

```bash
for POLICY in AmazonEKSWorkerNodePolicy AmazonEKS_CNI_Policy \
              AmazonEC2ContainerRegistryReadOnly AmazonSSMManagedInstanceCore; do
  aws iam attach-role-policy --role-name "KarpenterNodeRole-${CLUSTER_NAME}" \
    --policy-arn "arn:aws:iam::aws:policy/${POLICY}"
done
```

> In Karpenter v1, you put this **role name** in the EC2NodeClass `role:` field and Karpenter creates the instance profile for you. The name must match exactly ([see Troubleshooting](TROUBLESHOOTING.md#1-ec2-launches-but-never-joins-the-cluster)).

---

## 19. Step 2: Create the Karpenter controller IAM role (IRSA)

The **controller role** is for the Karpenter **pod** itself (not the nodes). Through IRSA, Karpenter's service account assumes this role so it can call EC2 (launch/terminate), read SSM/pricing, pass the node role, and read the SQS queue.

```
 Karpenter pod ─ service account "karpenter" ─(OIDC token)─► IAM: KarpenterControllerRole ─► EC2 / SQS / SSM APIs
```

Get the cluster's OIDC issuer URL.

```bash
OIDC_ENDPOINT=$(aws eks describe-cluster --name "${CLUSTER_NAME}" \
  --query "cluster.identity.oidc.issuer" --output text)
```

Cut out just the OIDC ID (the last part of the URL).

```bash
OIDC_ID=$(echo $OIDC_ENDPOINT | cut -d'/' -f5)
```

Write the trust policy: only the `karpenter` service account in `kube-system` may assume this role.

```bash
cat > /tmp/controller-trust-policy.json <<JSON
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": {
      "Federated": "arn:aws:iam::${AWS_ACCOUNT_ID}:oidc-provider/oidc.eks.${AWS_REGION}.amazonaws.com/id/${OIDC_ID}"
    },
    "Action": "sts:AssumeRoleWithWebIdentity",
    "Condition": {
      "StringEquals": {
        "oidc.eks.${AWS_REGION}.amazonaws.com/id/${OIDC_ID}:aud": "sts.amazonaws.com",
        "oidc.eks.${AWS_REGION}.amazonaws.com/id/${OIDC_ID}:sub": "system:serviceaccount:${KARPENTER_NAMESPACE}:karpenter"
      }
    }
  }]
}
JSON
```

Create the controller role.

```bash
aws iam create-role --role-name "KarpenterControllerRole-${CLUSTER_NAME}" \
  --assume-role-policy-document file:///tmp/controller-trust-policy.json
```

> *Controller permissions policy: to be added with the next part of the class.*

---

## 20. Step 3: Create the SQS queue for Spot interruptions

AWS gives a **2-minute warning** before taking back a Spot instance. EventBridge sends that warning to an **SQS queue**; Karpenter reads the queue and **cordons + drains the node early**, so pods move before the EC2 disappears.

```
 AWS (Spot warning / health event / rebalance / state change)
        │
        ▼
 EventBridge rules ──► SQS queue ──► Karpenter ──► launch replacement + drain old node
```

Create the queue (messages kept 5 minutes, encrypted at rest).

```bash
aws sqs create-queue --queue-name "${CLUSTER_NAME}" \
  --attributes '{"MessageRetentionPeriod":"300","SqsManagedSseEnabled":"true"}'
```

Save the queue URL and ARN.

```bash
QUEUE_URL=$(aws sqs get-queue-url --queue-name "${CLUSTER_NAME}" --query QueueUrl --output text)
QUEUE_ARN="arn:aws:sqs:${AWS_REGION}:${AWS_ACCOUNT_ID}:${CLUSTER_NAME}"
```

Write a queue policy that allows EventBridge to send messages into the queue.

```bash
cat > /tmp/sqs-policy.json <<JSON
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Service": ["events.amazonaws.com", "sqs.amazonaws.com"] },
    "Action": "sqs:SendMessage",
    "Resource": "${QUEUE_ARN}"
  }]
}
JSON
```

Wrap the policy as a queue attribute (SQS wants the policy as a JSON string).

```bash
jq -n --arg p "$(cat /tmp/sqs-policy.json)" '{Policy: $p}' > /tmp/sqs-attrs.json
```

Apply the policy to the queue.

```bash
aws sqs set-queue-attributes --queue-url "${QUEUE_URL}" --attributes file:///tmp/sqs-attrs.json
```

---

## 21. Step 4: Create the EventBridge rules

Four kinds of events matter to Karpenter. Each gets a rule that forwards to the queue.

| Rule | Event | Why |
|---|---|---|
| Spot interruption | `EC2 Spot Instance Interruption Warning` | 2-min notice, drain now |
| Rebalance | `EC2 Instance Rebalance Recommendation` | Spot at higher risk, early hint |
| Scheduled change | `AWS Health Event` | AWS maintenance on the instance |
| State change | `EC2 Instance State-change Notification` | Instance stopped/terminated outside Karpenter |

Create the Spot interruption rule.

```bash
aws events put-rule --name "KarpenterSpotInterruptionRule-${CLUSTER_NAME}" \
  --event-pattern '{"source":["aws.ec2"],"detail-type":["EC2 Spot Instance Interruption Warning"]}'
```

Create the rebalance recommendation rule.

```bash
aws events put-rule --name "KarpenterRebalanceRule-${CLUSTER_NAME}" \
  --event-pattern '{"source":["aws.ec2"],"detail-type":["EC2 Instance Rebalance Recommendation"]}'
```

Create the scheduled change (AWS Health) rule.

```bash
aws events put-rule --name "KarpenterScheduledChangeRule-${CLUSTER_NAME}" \
  --event-pattern '{"source":["aws.health"],"detail-type":["AWS Health Event"]}'
```

Create the instance state-change rule.

```bash
aws events put-rule --name "KarpenterInstanceStateChangeRule-${CLUSTER_NAME}" \
  --event-pattern '{"source":["aws.ec2"],"detail-type":["EC2 Instance State-change Notification"]}'
```

Point all 4 rules at the SQS queue.

```bash
for RULE in SpotInterruption Rebalance ScheduledChange InstanceStateChange; do
  aws events put-targets --rule "Karpenter${RULE}Rule-${CLUSTER_NAME}" \
    --targets "Id=KarpenterInterruptionQueue,Arn=${QUEUE_ARN}"
done
```

> The class guide used a loop that forwards **all** `aws.ec2` and `aws.health` events. That works but floods the queue; matching only the 4 event types above is what the official Karpenter setup does.

---

## 22. Step 5: Let the node role join the cluster (aws-auth)

EKS only lets IAM roles it knows join the cluster. We map the **Karpenter node role** to the node groups `system:bootstrappers` and `system:nodes`.

Add the node role to the `aws-auth` ConfigMap.

```bash
eksctl create iamidentitymapping --cluster "${CLUSTER_NAME}" --region "${AWS_REGION}" \
  --arn "arn:aws:iam::${AWS_ACCOUNT_ID}:role/KarpenterNodeRole-${CLUSTER_NAME}" \
  --username "system:node:{{EC2PrivateDNSName}}" \
  --group "system:bootstrappers" --group "system:nodes"
```

Check that the role was added.

```bash
kubectl describe configmap aws-auth -n kube-system
```

> **Newer way (access entries):** if your cluster uses EKS access entries instead of aws-auth, one command does the same job:
> `aws eks create-access-entry --cluster-name "${CLUSTER_NAME}" --principal-arn "arn:aws:iam::${AWS_ACCOUNT_ID}:role/KarpenterNodeRole-${CLUSTER_NAME}" --type EC2_LINUX`

---

## 23. Step 6: Install Karpenter with Helm

*(coming later)*

---

# Part 3: Production

## 24. Cost cutting strategies: the big picture

**Cost optimisation with Karpenter** means paying only for the compute your pods really need, at the cheapest price AWS offers right now. All of it is set in **YAML** (NodePool + pod requests), not in the AWS console.

- **Cheaper price per CPU:** Spot instead of On-Demand, Graviton (ARM) instead of Intel/AMD.
- **Fewer nodes:** consolidation packs pods tightly and deletes idle nodes.
- **Smaller requests:** right-size pod CPU/memory so nodes aren't wasted on "just in case".

**Analogy:** running a taxi fleet. Rent cars at the discount lot (**Spot**), choose fuel-efficient models (**Graviton**), send empty cars home (**consolidation**), and stop booking a 7-seater for one person (**right-sizing**). Keep a few owned cars for VIPs (**On-Demand pool**).

```
            Your monthly EC2 bill
                    │
   ┌────────────────┼──────────────────┬───────────────────┬──────────────────┐
   ▼                ▼                  ▼                   ▼                  ▼
 1. Spot +        2. Graviton       3. Consolidation    4. Right-size       5. Separate pools
 On-Demand mix    (ARM) first       (fewer nodes)       pods (VPA)          by priority
 price per hour   price per CPU     number of nodes     size of requests    right price per workload
```

| # | Strategy | What it cuts | Where you set it |
|---|---|---|---|
| 1 | Spot + On-Demand mix | Price per hour (Spot is up to ~90% cheaper) | NodePool `karpenter.sh/capacity-type` |
| 2 | Graviton (ARM) first | Price per CPU (~20% cheaper, better price-performance) | NodePool `kubernetes.io/arch` + instance families |
| 3 | Aggressive consolidation | Number of idle/half-empty nodes | NodePool `disruption:` |
| 4 | Right-size with VPA | Over-sized pod requests → smaller nodes | VPA recommendations → Deployment `resources.requests` |
| 5 | Separate pools by priority | Expensive On-Demand only for critical apps | Multiple NodePools + taints/tolerations + `weight` |

> Class guide claim: **50–80%** compute savings. Real savings depend on your workloads; measure before/after with Cost Explorer (filter by tag `karpenter.sh/nodepool`).

**One-liner:** *Karpenter cuts cost by buying cheaper nodes (Spot, Graviton), running fewer of them (consolidation), and making pods ask only for what they use (right-sizing).*

---

## 25. Strategy 1: Spot + On-Demand mix

**Spot instances** are spare EC2 capacity sold at a big discount (up to ~90% off), but AWS can take them back with a **2-minute warning**. Allowing both Spot and On-Demand in a NodePool lets Karpenter **use Spot first and fall back to On-Demand** when Spot isn't available.

- **Spot for stateless:** web, APIs, batch, CI runners. If a node is taken back, pods just restart elsewhere.
- **On-Demand for stateful/critical:** databases, StatefulSets, payment services.
- **Safe because of the SQS queue:** the interruption queue (Part 2, Step 3–4) lets Karpenter drain the node before it disappears.

```yaml
# example only: NodePool requirements
- key: karpenter.sh/capacity-type
  operator: In
  values: ["spot", "on-demand"]   # Spot preferred; no Spot capacity → On-Demand
```

**How Karpenter picks:**

```
Pending pods ──► Is Spot allowed? ──yes──► try Spot (price-capacity-optimized,
                       │                   from many instance types/AZs)
                       │                          │ no capacity
                       no                          ▼
                       └──────────────────► launch On-Demand (cheapest fit)
```

| Example (class guide, us-east-1 style prices) | Per hour | 100 nodes × 730 h/month |
|---|---|---|
| m5.xlarge On-Demand | ~$0.192 | ~$14,000 |
| m5.xlarge Spot | ~$0.04 (varies) | ~$2,900 |
| **Saved** | | **~$11,000/month** |

> The class slide said ~$14,000 saved; working it out (0.152 × 730 × 100) gives ~$11,000 saved. Either way: huge. Spot prices change, check your region.

**Tip:** allow **many instance types** (several families + sizes). More choices = Karpenter finds Spot capacity more often and gets interrupted less.

**One-liner:** *Allow both capacity types; Karpenter launches Spot first and falls back to On-Demand, while the SQS queue handles the 2-minute warning.*

---

## 26. Strategy 2: Graviton (ARM) first

**AWS Graviton** instances (families ending in **g**: `m7g`, `c7g`, `r7g`, `m6g`…) use ARM64 CPUs built by AWS. They're about **20% cheaper** than similar x86 instances and give up to **40% better price-performance** for many web workloads.

- **Allow both archs:** `arm64` + `amd64`, so Karpenter can choose Graviton when it's cheaper.
- **Images must be multi-arch:** if your image is only `amd64`, it crashes on ARM (`exec format error`).
- **Karpenter picks by price, not by list order:** Graviton usually wins because it's cheaper. To *force* a preference, use a weighted NodePool (Strategy 5).

```yaml
# example only: NodePool requirements
- key: kubernetes.io/arch
  operator: In
  values: ["arm64", "amd64"]          # allow both
- key: karpenter.k8s.aws/instance-family
  operator: In
  values: ["m7g", "m6g", "c7g", "c6g", "m6i", "c6i"]   # Graviton + Intel fallback
```

> **Correction to class guide:** it says families are "ordered by preference (cheapest first)". Karpenter **ignores the order** of `values`; it simply picks the cheapest instance that fits from the whole list.

Build one image that runs on both x86 and ARM (multi-arch) and push it.

```bash
docker buildx build --platform linux/amd64,linux/arm64 -t <account>.dkr.ecr.<region>.amazonaws.com/myapp:1.0 --push .
```

Check a pod's image supports ARM before allowing `arm64` (look for `linux/arm64` in the output).

```bash
docker buildx imagetools inspect <image>
```

**One-liner:** *Allow arm64 + amd64 and Graviton families; Karpenter picks the cheaper Graviton node as long as your images are multi-arch.*

---

## 27. Strategy 3: Aggressive consolidation

**Consolidation** (Part 1, section 6) removes empty nodes and repacks pods from underused nodes onto fewer/cheaper ones. "Aggressive" means using `WhenEmptyOrUnderutilized` with a **short wait**.

- **`WhenEmptyOrUnderutilized`:** delete empty nodes **and** repack half-used ones (not just empty).
- **`consolidateAfter: 30s`:** how long a node must stay a candidate before Karpenter acts. Short = faster savings, more pod restarts.
- **Budget `nodes: "10%"`:** never disrupt more than 10% of nodes at once, so the app stays up.

```yaml
# example only: inside NodePool spec
disruption:
  consolidationPolicy: WhenEmptyOrUnderutilized
  consolidateAfter: 30s      # aggressive, fine for stateless apps
  budgets:
    - nodes: "10%"           # max 10% of nodes replaced at a time
```

| Setting | Stateless (web/API/batch) | Stateful / sensitive |
|---|---|---|
| `consolidationPolicy` | `WhenEmptyOrUnderutilized` | `WhenEmpty` |
| `consolidateAfter` | `30s`–`1m` | `10m`+ |
| Protect a pod | — | annotation `karpenter.sh/do-not-disrupt: "true"` |
| Also needed | PodDisruptionBudgets (PDB) so not all replicas move at once | PDB |

**One-liner:** *Consolidation with WhenEmptyOrUnderutilized + short consolidateAfter deletes and repacks nodes quickly; budgets and PDBs keep it safe.*

---

## 28. Strategy 4: Right-size pods with VPA

**Karpenter sizes nodes from pod requests.** If pods request 2 CPU but use 0.2, Karpenter buys big nodes for nothing. The **Vertical Pod Autoscaler (VPA)** in **recommendation mode** watches real usage and tells you the right requests.

- **Recommendation mode (`updateMode: "Off"`):** VPA only suggests; it doesn't restart pods.
- **You lower the requests** in your Deployment (or Helm values) based on the suggestion.
- **Smaller requests → more pods per node → fewer/smaller nodes** from Karpenter.

```
Before: pod requests 2 CPU, uses 0.2  → Karpenter launches 4xlarge nodes  💸
VPA says: "request 250m"
After:  pod requests 250m             → same pods fit on 1 large node     💰
```

```yaml
# example only: VPA in recommendation mode
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler
metadata:
  name: myapp-vpa
spec:
  targetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: myapp
  updatePolicy:
    updateMode: "Off"        # recommend only
```

Read VPA's recommended CPU/memory for the app (look at `Target`).

```bash
kubectl describe vpa myapp-vpa
```

> VPA isn't built into EKS; install it first (from the kubernetes/autoscaler repo). Don't let VPA *auto-update* the same metric HPA scales on.

**One-liner:** *VPA tells you what pods really use; you lower requests, and Karpenter launches smaller, fewer nodes.*

---

## 29. Strategy 5: Separate NodePools by priority

Different workloads deserve different prices. Make **several NodePools**: On-Demand for critical apps, Spot for everything else. Use **taints/tolerations** or **nodeSelectors** to send each app to the right pool, and **`weight`** to say which pool Karpenter should try first.

| Pool | Workloads | Capacity | Cost |
|---|---|---|---|
| `critical` | Payments, databases, StatefulSets | On-Demand only | 💲💲💲 |
| `general` (default, weight 50) | Web, APIs, microservices | Spot + On-Demand fallback | 💲 |
| `batch` | Reports, CI runners, ML jobs | Spot only, consolidate fast | 💲 (cheapest) |

```
            ┌── toleration "critical" ──► NodePool critical  (On-Demand)
 Pods ──────┼── no special toleration ──► NodePool general   (Spot → OD)
            └── toleration "batch" ─────► NodePool batch     (Spot only)
```

```yaml
# example only: critical pool (On-Demand, tainted)
apiVersion: karpenter.sh/v1
kind: NodePool
metadata:
  name: critical
spec:
  template:
    spec:
      requirements:
        - key: karpenter.sh/capacity-type
          operator: In
          values: ["on-demand"]
      taints:
        - key: workload
          value: critical
          effect: NoSchedule
      nodeClassRef: { group: karpenter.k8s.aws, kind: EC2NodeClass, name: default }
  disruption:
    consolidationPolicy: WhenEmpty
    consolidateAfter: 10m
```

```yaml
# example only: payments Deployment opts in to the critical pool
tolerations:
  - key: workload
    value: critical
    effect: NoSchedule
nodeSelector:
  karpenter.sh/nodepool: critical
```

**`weight`:** if a pod fits several pools, Karpenter tries the pool with the **higher weight** first (e.g. a Spot+Graviton pool with `weight: 100`, a plain On-Demand pool with `weight: 10`).

**One-liner:** *Separate NodePools by priority: On-Demand for critical, Spot for the rest; taints/tolerations steer pods, weight sets which pool is tried first.*

---

## 30. How to implement: step by step

All 5 strategies come together in **one cost-optimised NodePool** plus a few app changes.

| Step | Do | Strategy |
|---|---|---|
| 1 | Make sure the SQS interruption queue + EventBridge rules exist (Part 2) | 1 (safe Spot) |
| 2 | Build multi-arch images (amd64 + arm64) | 2 |
| 3 | Apply a general NodePool: Spot + OD, arm64 + amd64, many families, consolidation, budget, limits | 1, 2, 3 |
| 4 | Apply a `critical` On-Demand NodePool with a taint; add tolerations to critical apps | 5 |
| 5 | Add PDBs to every Deployment | 3 (safety) |
| 6 | Install VPA in `Off` mode, lower requests after a week of data | 4 |
| 7 | Measure: Cost Explorer before vs after, nodes by capacity type | all |

```yaml
# example only: general-purpose cost-optimised NodePool
apiVersion: karpenter.sh/v1
kind: NodePool
metadata:
  name: general
spec:
  weight: 50
  template:
    spec:
      requirements:
        - key: karpenter.sh/capacity-type        # Strategy 1
          operator: In
          values: ["spot", "on-demand"]
        - key: kubernetes.io/arch                # Strategy 2
          operator: In
          values: ["arm64", "amd64"]
        - key: karpenter.k8s.aws/instance-category
          operator: In
          values: ["c", "m", "r"]                # many families = more Spot capacity
        - key: karpenter.k8s.aws/instance-size
          operator: In
          values: ["large", "xlarge", "2xlarge", "4xlarge"]
      nodeClassRef: { group: karpenter.k8s.aws, kind: EC2NodeClass, name: default }
      expireAfter: 720h                          # replace nodes every 30 days (fresh AMIs)
  limits:
    cpu: 200                                     # hard cost ceiling
  disruption:                                    # Strategy 3
    consolidationPolicy: WhenEmptyOrUnderutilized
    consolidateAfter: 30s
    budgets:
      - nodes: "10%"
```

Apply the NodePool.

```bash
kubectl apply -f nodepool-general.yaml
```

See which nodes are Spot vs On-Demand, their instance type and architecture.

```bash
kubectl get nodes -L karpenter.sh/capacity-type,node.kubernetes.io/instance-type,kubernetes.io/arch
```

List the NodeClaims Karpenter created (one per node it launched).

```bash
kubectl get nodeclaims
```

Watch consolidation decisions in Karpenter's logs (look for `disrupting` / `consolidation`).

```bash
kubectl logs -n kube-system -l app.kubernetes.io/name=karpenter -f | grep -i -E "disrupt|consolidat"
```

**One-liner:** *Implement cost cutting in YAML: one Spot+Graviton NodePool with consolidation and limits, one On-Demand pool for critical apps, multi-arch images, PDBs, and VPA-tuned requests.*

---

## 31. Real production use cases

> Examples from the class guide; the savings % are the guide's illustrative numbers, not measured by me.

| Scenario | Problem | Karpenter's role | Savings (guide) |
|---|---|---|---|
| **E-commerce flash sale** | Traffic spikes 100× in 5 min | Launch hundreds of Spot nodes in ~2 min, remove them after the sale | ~70% vs always-on fleet |
| **ML platform** | GPUs needed for training, idle 20 h/day | Scale GPU nodes 0 → 50 for training, back to 0 | ~90% GPU cost |
| **Fintech API** | Critical payments + batch reports | 2 NodePools: On-Demand for payments, Spot for batch | ~45% overall |
| **SaaS multi-tenant** | Each customer's load unpredictable | One NodePool serves all tenants | No over-provisioning buffer |
| **CI/CD runners** | 0–100 build jobs at once | Spot nodes for build pods, removed when idle | ~80% vs fixed runner fleet |

**Karpenter + KEDA (advanced pattern):** **KEDA** scales **pods** from 0 based on events (queue depth, Kafka lag, cron). Karpenter then scales **nodes** for those pods. Queue empty → pods 0 → nodes 0 → **cost 0**.

```
 SQS/Kafka messages ↑ ──► KEDA adds pods ──► pods Pending ──► Karpenter adds Spot nodes
 queue empty        ──► KEDA → 0 pods   ──► nodes empty  ──► Karpenter deletes nodes 💰
```

**One-liner:** *KEDA scales pods on events, Karpenter scales nodes for them: together they scale from zero to production and back to zero.*

---

## 32. Interview Questions

### ⭐ Very Important

**Q. What are the 2 major differences between Karpenter and Cluster Autoscaler?**
1. **Fast + cheaper:** Karpenter provisions nodes within **30–60 seconds** and saves cost by removing/replacing underused nodes and using Spot.
2. **Right-sized EC2:** Cluster Autoscaler is tied to a **fixed instance type** per node group. Karpenter looks at the pending pods' load and launches **only the correct size EC2** needed.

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

**Q10. Why does Karpenter need at least one managed node group?**
Karpenter runs as a pod. It can't launch its own first node, so it needs an existing node group (or Fargate) to run on.

**Q11. How does Karpenter know which subnets and security groups to use?**
By tag. Subnets and SGs tagged `karpenter.sh/discovery: <cluster-name>` are selected in the EC2NodeClass. No tags = no nodes.

**Q12. Node role vs controller role?**
Node role = the EC2's passport (join cluster, CNI, pull ECR, SSM). Controller role = for the Karpenter pod via IRSA, to call EC2/SSM/SQS APIs and pass the node role.

**Q13. Why the SQS queue and EventBridge rules?**
AWS sends a 2-minute Spot interruption warning (plus rebalance, health and state-change events). EventBridge forwards them to SQS; Karpenter reads the queue and drains the node before it's taken away.

**Q14. What does `aws eks update-kubeconfig` do?**
Adds the cluster endpoint, CA cert and an `aws eks get-token` auth command to `~/.kube/config`, so kubectl can talk to the EKS cluster.

**Q15. How do you cut EKS compute cost with Karpenter?**
Five ways: Spot + On-Demand mix, Graviton (ARM) instances, aggressive consolidation, right-sized pod requests (VPA), and separate NodePools so only critical apps use On-Demand. All set in NodePool YAML and pod specs.

**Q16. How does Karpenter handle Spot interruptions?**
AWS sends a 2-minute warning → EventBridge → SQS queue → Karpenter cordons and drains the node and launches a replacement, so pods move before the instance is reclaimed.

**Q17. If you list instance families in a NodePool, does Karpenter use them in that order?**
No. Order is ignored; Karpenter picks the cheapest instance that fits from the whole allowed list. Use NodePool `weight` to prefer one pool over another.

**Q18. What must you check before allowing arm64 (Graviton)?**
That every container image is multi-arch (has a `linux/arm64` variant), otherwise pods fail with `exec format error`.

**Q19. How do you stop consolidation from disrupting a critical pod?**
Add PDBs, set a disruption budget, use `WhenEmpty` for that pool, or annotate the pod with `karpenter.sh/do-not-disrupt: "true"`.

**Q20. How does VPA help Karpenter save money?**
Karpenter sizes nodes from pod requests. VPA (recommendation mode) shows real usage, you lower inflated requests, and Karpenter launches smaller/fewer nodes.
