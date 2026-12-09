---
title: "Kueue could admit a GPU job before Karpenter had a node for it. v0.21 adds a wait."
description: "Kueue v0.21 adds an alpha CapacityBuffer admission check so a workload is admitted only after Karpenter reports room for it. The Kubernetes blog also lists what the alpha still can't do."
pubDate: 'Dec 09 2026 09:00'
imageHeadline: 'Quota for 16 GPUs, zero GPU nodes'
imageTag: 'Kueue + Karpenter'
imageExpression: 'squint'
heroImage: '../../assets/post-images/kueue-karpenter-capacitybuffer-admission.png'
imageTheme: 'red'
---

Jigisha Patil of Amazon wrote on the [Kubernetes blog](https://kubernetes.io/blog/2026/12/08/kueue-karpenter-capacitybuffers/) (Dec 8) about a gap between two batch-scheduling tools. Kueue decides when a workload may start. An autoscaler such as Karpenter adds the nodes it needs. Until now, Kueue could admit a job before Karpenter had the nodes for it, because Kueue had no way to ask Karpenter for capacity and wait until it was ready.

## Quota is not capacity

Kueue admits a workload when its ClusterQueue has enough quota. The post's point is that quota is a budget: how much CPU or how many GPUs a team may use, not how many nodes exist right now. Its example: a team can have quota for 16 GPUs while the cluster has no GPU nodes at all, because they are only added when needed.

When Kueue admits such a workload, the job starts and creates its Pods, but there is nowhere to run them yet. The Pods stay `Pending` until new nodes are ready, and the workload holds quota that other workloads in the queue could have used. The post says distributed training is worse: its workers only make progress together, so the ones that start first sit idle on expensive accelerators until the nodes for the others arrive.

Kueue already has a fix for Cluster Autoscaler, the `ProvisioningRequest` admission check. Karpenter does not implement `ProvisioningRequest`, so Karpenter clusters had no way to make Kueue wait.

## What v0.21 adds

Kueue v0.21 adds a `CapacityBuffer` admission check, an alpha feature. A CapacityBuffer asks an autoscaler to keep room in the cluster for a number of Pods of a given shape. The flow the post describes:

1. Kueue reserves quota for the workload, as usual.
2. Kueue creates a CapacityBuffer for the workload's Pods.
3. Karpenter sees the CapacityBuffer and tries to make room, adding nodes if needed.
4. Once Karpenter reports room, Kueue admits the workload and the job starts on that capacity.

If capacity doesn't arrive before the configured timeout, Kueue releases the quota, puts the workload back in the queue, and tries again later.

## Setup

You need Kueue v0.21 or later with the alpha APIs installed and the `CapacityBufferACC` feature gate enabled, plus Karpenter v1.14 or later with its alpha `CapacityBuffer` feature gate enabled. A `CapacityBufferConfig` names the resources that need capacity first and how long to wait:

```yaml
apiVersion: kueue.x-k8s.io/v1alpha1
kind: CapacityBufferConfig
metadata:
  name: capacity-buffer-config
spec:
  managedResources:
  - nvidia.com/gpu
  timeoutSeconds: 600
```

`timeoutSeconds` is optional. If it is unset, Kueue waits without a limit. The post advises setting it long enough to cover how long new nodes take to start in your cluster. An `AdmissionCheck` with the `kueue.x-k8s.io/capacity-buffer` controller refers to the config, and a ClusterQueue lists that AdmissionCheck.

## Limits: what the alpha doesn't do yet

The post is open about the rough edges, and they matter more than the happy path:

- Kueue deletes a workload's CapacityBuffer once its Pods are created, so it can't hold the buffer while the workload runs. The post says capped CapacityBuffers upstream would fix that.
- Each autoscaler reports CapacityBuffer status in its own way, and Karpenter's can say a buffer has room while its new nodes are still starting. A common status condition that reports only capacity on ready nodes is proposed.
- Karpenter doesn't yet say whether missing capacity is temporarily unavailable or can't be provisioned at all. Kueue therefore can't reject a hopeless workload and waits until the timeout.

The second item is the one to read twice. The check waits for Karpenter's signal, and the post says that signal can precede ready nodes. The post doesn't quantify how often that happens or how large the gap is. It also gives no measurements of the feature, so there is no number here for idle GPU time saved.

## What I'd take from it

If you run Kueue on a Karpenter cluster with GPU queues, the problem described is easy to recognize: quota says yes, nodes say not yet. The alpha is a way to try the fix, with a timeout as the safety valve. Given the listed gaps, I'd treat it as something to test on a non-critical queue first. The design is in KEP-5133, and the post invites feedback in the Kueue and Karpenter repositories.

*This post summarizes the Kubernetes blog article linked above. I haven't run this setup.*
