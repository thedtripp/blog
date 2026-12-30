---
title: "Kubernetes 1.38 raised the write ceiling 2.7x by allocating less, not by touching etcd"
description: "The Kubernetes v1.38 post on API server write throughput says large-cluster writes now hit Go's garbage collector, not etcd. This covers what it measured, what changed and what to check."
pubDate: 'Dec 30 2026 09:00'
imageHeadline: '1,800 to 4,800 QPS by allocating less'
imageTag: 'Kubernetes'
imageExpression: 'lightbulb'
heroImage: '../../assets/post-images/kubernetes-api-server-gc-wall-write-throughput.png'
imageTheme: 'green'
---

[The Kubernetes blog's v1.38 post on API server write throughput](https://kubernetes.io/blog/2026/12/29/kubernetes-v1-38-api-server-write-throughput/) (Dec 29, by Marek Siarkowicz and Jeffrey Ying of Google) argues that when a large cluster slows down, etcd is usually not the culprit anymore. The bottleneck it describes is `kube-apiserver` allocating memory faster than Go's garbage collector can clean up.

## The ceiling

Updating an object means decoding, converting, merging and re-encoding the whole object. The post says that allocates up to 150x more bytes than the object's own size, so even a small Pod status patch can allocate megabytes. Real production Pods "routinely reach tens of kilobytes."

The post says the Go runtime hits a hard ceiling around 6 to 8 GB/s of sustained allocation regardless of core count. At that rate, atomic compare-and-swap contention in the garbage collector's sweep phase consumes most of the CPU. Raising `GOGC` only buys temporary headroom with bigger heaps, and adding API server replicas only delays the limit, because every replica still decodes every write into its own watch cache.

So the post's model is simple: max healthy write QPS is roughly the allocation ceiling divided by bytes allocated per write.

## What changed in v1.38

The post credits a community-wide push by SIG API Machinery and SIG Scalability. Its headline figures: per-request bytes allocated down 30% since the last release, with updates and patches down 40% and watches down 73%.

- Server-side apply field tracking had accounted for more than half of write-path allocations. Interning `managedFields` strings cut another 30% off Protobuf watch allocations, and KEP-5958 lets clients opt out of fetching `managedFields` at all.
- Declarative validation and CEL admission changes trimmed 10% to 20% in their respective paths.
- Watch changes removed defensive `DeepCopy` calls and streamed the initial state, which let watch lists (KEP-3157) go GA.

In the post's benchmark (a `c4d-standard-96` GCE VM, 10,000 stored 30 KB Pods, 10 cluster-wide watchers, sustained Pod status patches), the healthy write ceiling went from 1,800 QPS in v1.36 to 3,000 in v1.37 and 4,800 in v1.38. Every release saturated near the same 8 GB/s, so the gain came from allocating less per write, 4,472 KiB down to 1,586 KiB. At a fixed 1,000 writes/s, API server CPU fell from 15.6 cores in v1.36 to 7.1 in v1.38, and patch P99 latency from 98 ms to 51 ms.

## The fallback problem

The post also describes why overload used to stick. Once the server hits the allocation limit, it falls back to paths that allocate more: listing straight from etcd when the watch cache lags more than 3 seconds, retrying optimistic-concurrency conflicts by re-decoding raw objects, and force-closing slow watchers, whose clients then reconnect and re-list. The post says that cut throughput in half until client traffic dropped 2x to 3x.

The post names two fixes. Conflict retries are now served from the watch cache, and the post reports conflicts holding at 15% where they previously jumped from 5% to 100%. Stalled watchers are caught up in the background instead of dropped (`WatchCacheStallResume`), and the post says watcher terminations fell 100x.

## What the post doesn't say

- These are the authors' own benchmarks, on one VM shape with one Pod size and one workload (status patches). Your mix of verbs and object sizes will differ.
- The post says the conflict-retry change increases TXN latency, traded for more sustainable throughput.
- It names the remaining gap itself: the API server still decodes and encodes whole objects for small updates.

## What I'd take from it

If you run large clusters, the useful change is where to look: API server allocation rate and GC CPU, not just etcd latency. The post says `ConsistentGetFromCache` and `WatchCacheStallResume` are on by default in v1.38 and that operators benefit automatically on upgrade, so it may be worth watching those metrics before and after you move to 1.38.

*This post summarizes the Kubernetes blog article and adds my own reading. I haven't run these benchmarks myself.*
