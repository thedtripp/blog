---
title: "Same 2001m of CPU, 0.33% pressure or 99.63%: what Kubernetes PSI shows that utilization hides"
description: "A Kubernetes blog post runs one busy workload three ways on a two-CPU node. CPU usage barely moves, but Linux pressure stall information swings from under 1% to 99.6%."
pubDate: 'Dec 02 2026 09:00'
imageHeadline: '2001m CPU, 0.33% vs 99.63% pressure'
imageTag: 'Kubernetes PSI'
imageExpression: 'point'
heroImage: '../../assets/post-images/psi-same-cpu-usage-different-pressure.png'
imageTheme: 'purple'
---

Nitin Ware, who works on latency-sensitive AI inference services, wrote up a small experiment on the [Kubernetes blog](https://kubernetes.io/blog/2026/12/01/using-psi-to-diagnose-kubernetes-resource-contention/) (Dec 1). He ran the same busy workload in different configurations on a node restricted to two CPUs. In the first two runs, `kubectl top` showed the node using 2001m of CPU, so both CPUs were fully busy. CPU pressure was 0.33% in one run and 99.63% in the other.

## What PSI measures

CPU utilization says how busy the CPUs are. Linux Pressure Stall Information (PSI) says how much time work spent waiting for a CPU. The post's example: a node can be fully utilized with two tasks on two CPUs, or with six tasks competing for those same CPUs. Utilization looks similar in both cases, but the waiting is very different.

The `some` figure is the share of time at least one task was ready to run but waiting. The kernel reports it as averages over 10, 60 and 300 seconds, and the author uses `avg10` because it reacts quickly. The kubelet exposes PSI, and the post says the metrics are stable from Kubernetes v1.36. The kubelet Summary API shows it per node, pod and container. In Prometheus, the cAdvisor metric is `container_pressure_cpu_waiting_seconds_total`.

## The three runs

The test used a kind cluster on a four-CPU machine, with two CPUs given to the worker node. Each number is the average of 12 readings, 10 seconds apart, taken after a 60-second settle.

- **Run A, one pod with two busy loops:** the node used 2001m and CPU pressure was 0.33%. Each loop had a CPU to itself.
- **Run B, three pods with six loops:** the node still used 2001m, but CPU pressure was 99.63%. Only two loops can run at once.
- **Run C, one pod with two loops and a 500m CPU limit:** the node used about 0.51 of its two CPUs, leaving three quarters idle, yet `some.avg10` averaged 75.23%.

In run B, the per-pod view was also misleading. Each pod showed only 616m to 708m of CPU, against 1991m for the single pod in run A, even though each still ran two busy loops. Nothing in `kubectl top` shows the waiting. Pod-level PSI did: 69%, 99.73% and 99.79% in the last reading.

In run C, the container was throttled in 1,905 CFS periods. The post's reading is that the pod's own limit caused the pressure, so adding node capacity wouldn't reduce it while the limit stays at 500m.

## How the author would use it

- High utilization, low pressure: the work fits. Utilization alone isn't a problem.
- High utilization, high pressure: more runnable work than CPU. Look at what else is scheduled on the node, at CPU requests, and at placement.
- High pressure on a pod while the node has spare CPU: the pod is probably held back by its own limit. Check the throttling counters.

## Limits

- This is one author's test on one kind cluster (kind v0.33.0, Kubernetes v1.36.1), with synthetic busy loops, not production traffic.
- The author doesn't recommend a universal PSI threshold. A level that's normal for a batch job could be a problem for a latency-sensitive API, so compare against the workload's own baseline and check whether pressure rose along with latency or queue depth.
- PSI doesn't prove a cause. The author would compare it with application metrics and traces before drawing a conclusion.
- The node-level figures here come from the kind worker container's cgroup, not the host's `/proc/pressure/cpu`.

*This post summarizes the source article. I haven't run the experiment myself.*
