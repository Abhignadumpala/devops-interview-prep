# Day 51 - Karpenter: Troubleshooting

[← Back to Day 51 notes](README.md)

## 1. EC2 launches but never joins the cluster

| | |
|---|---|
| **Symptom** | Instance shows in the EC2 console, but never appears in `kubectl get nodes` |
| **Cause** | The `role:` in the EC2NodeClass doesn't exactly match `KarpenterNodeRole-${CLUSTER_NAME}`, or the role isn't in aws-auth / access entries |
| **Fix** | Make the names match exactly, and check the mapping |

Check the role name Karpenter is using.

```bash
kubectl get ec2nodeclass default -o jsonpath='{.spec.role}'
```

Check that the node role is mapped in aws-auth.

```bash
kubectl describe configmap aws-auth -n kube-system
```

## 2. Pods stay Pending, no EC2 is launched

| | |
|---|---|
| **Symptom** | Pods Pending, no new instance, Karpenter logs mention no subnets / security groups found |
| **Cause** | Subnets or SG are missing the `karpenter.sh/discovery` tag (most common reason Karpenter fails to provision) |
| **Fix** | Tag them ([README section 17](README.md#17-tag-subnets-and-security-groups)) |

List the subnets that have the discovery tag.

```bash
aws ec2 describe-subnets --filters "Name=tag:karpenter.sh/discovery,Values=${CLUSTER_NAME}" \
  --query "Subnets[].SubnetId" --output text
```

Read the Karpenter controller logs.

```bash
kubectl logs -n kube-system -l app.kubernetes.io/name=karpenter --tail=50
```

## 3. Pods crash with `exec format error` after allowing Graviton

| | |
|---|---|
| **Symptom** | Pods on new `m7g`/`c7g` nodes go `CrashLoopBackOff`, logs show `exec format error` |
| **Cause** | Image is built only for `amd64`, but Karpenter put it on an `arm64` (Graviton) node |
| **Fix** | Rebuild the image multi-arch, or pin that app to x86 with `nodeSelector: kubernetes.io/arch: amd64` |

Check which architectures an image supports.

```bash
docker buildx imagetools inspect <image>
```
