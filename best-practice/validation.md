---
title: "Pre-production validation"
---

## Introduction

Before running a long validation campaign, decide which capabilities the deployment needs. Start from the managed unit and how it changes. Single-Pod and multi-Pod patterns describe instance composition; role dependencies and discovery connect services; coordination limits cross-role progress. Recovery, updates, selective retirement, and rollback respectively control failure scope, resource reuse, member selection, and configuration restoration.

Warmup, dynamic ports, ScalingAdapter, and shared cache solve distinct problems, so enabling every feature is unnecessary. Keep ownership explicit: engines own inference and cache protocols, Routers own request routing, external handlers own drain, and RBG owns orchestration. Validate how these systems cooperate, not only whether Pods report Running.

## Test the lifecycle with consistent requests

Use an isolated namespace, and record the full context of each run: controller and CRD versions, engine image digests, model revisions, devices, network configuration, desired replicas, and policies. Multi-node tests also need the actual member placement and device distribution. Without these records, later results are difficult to compare or explain.

| Test | Action | Acceptance evidence |
| --- | --- | --- |
| Initial deployment | Create single-Pod, multi-Pod, and PD services | Correct topology, arguments, probes, endpoints, and actual inference |
| Scale-out | Set role-specific targets | New instances become ready and Router uses them; progress follows policy |
| Member failure | Inject a Worker fault in isolation | Only the affected instance recovers; others serve; backoff and budget are observed |
| Canary | Limit update scope | Revisions match scope; answers, errors, and latency satisfy acceptance checks |
| Rollback | Pause, compare history, restore | Target revisions converge, external resources remain compatible, requests recover |
| Selective retirement | Exclude an identity while scaling down; wait before scale-up | Survivors retain identities, retired members stop receiving traffic, new identities match targets |
| Deletion | Exercise configured preDelete | Traffic removal, drain, and label release complete without stuck members |
| Warmup and cache | Compare cold, warmed, and shared-cache behavior | Verified files match placement; external hits have log and metric evidence |

Define latency and error thresholds for the application before testing. Example values or a single successful request are not capacity guarantees. Keep fault injection controlled, and save configuration and logs before changing anything.

## Separate controller and engine stress tests

Controller scale and engine performance fail for different reasons, so test them separately. KWOK (Kubernetes WithOut Kubelet) simulates nodes and Pod state for large-scale orchestration tests. It does not simulate GPU computation, model loading, RDMA, or request latency. Use upstream `test/stress` in a dedicated cluster with matching source.

After preparing KWOK and the controller according to [stress testing practice](https://github.com/sgl-project/rbg/blob/main/doc/best-practice/en/09-stress-testing-and-tuning.md), run the stress test in the upstream RBG repository. The test creates, updates, and deletes resources; don't target production:

```bash
go run ./test/stress/ \
  --namespace=stress-test \
  --total-rbgs=100 \
  --roles-per-rbg=3 \
  --lws-roles=1 \
  --lws-size=4 \
  --create-qps=5 \
  --update-qps=5 \
  --delete-qps=5 \
  --in-place-update=true \
  --use-kwok-nodes=true \
  --output-dir=/tmp/rbg-stress-results \
  --timeout=30m
```

Five QPS means five submitted resource operations per second, not five inference requests. Compare the submission rate with actual completion throughput for each phase. Inspect P50 and P99 latency (50th and 99th percentiles), errors, API throttling, resourceVersion conflicts, and controller CPU and memory using the reports, per-operation CSV, and logs.

For CPU, heap, and goroutine details, enable Go `pprof` profiling only with controlled access in the test environment. Identify the bottleneck before raising reconcile concurrency, API QPS, or resource limits. Retest one variable at a time so that you don't move the bottleneck to the API server. Upstream measurements are not universal thresholds.

Engine stress tests require real devices, fixed input and output lengths, controlled concurrency, and measurements of throughput, first-token latency, inter-token latency, end-to-end latency, errors, and cache hits. Include scale-out, update, and recovery periods, not only steady state; production traffic rarely stays in steady state.

## Production checklist

- [ ] CRDs, controller, and webhook support all used fields; upgrade and downgrade procedures are rehearsed.
- [ ] GPU and RDMA plugins, labels, topology, model storage, and permissions are available.
- [ ] Replicas and per-instance Pod and device counts are budgeted separately, with rollout and recovery headroom.
- [ ] Probes reflect engine readiness; DNS, topology files, and Router discovery work during scaling.
- [ ] Multiple replica writers, if enabled, have aligned bounds and stabilization; missing scaling metrics are not interpreted as zero load.
- [ ] Recovery scope, limits, lifecycle handlers, and alerts have been tested.
- [ ] Canary and rollback checks inspect actual images and revisions; models, Profiles, and external policies have recoverable versions.
- [ ] Node-cache capacity and eviction policies are defined.
- [ ] Shared-cache isolation and fallback behavior are defined.
- [ ] Controller logs, engine logs, metrics, and pre-release configuration are stored outside instances.

For more information, see [stress testing and tuning](https://github.com/sgl-project/rbg/blob/main/doc/best-practice/en/09-stress-testing-and-tuning.md), [monitoring](/docs/features/monitoring), and [Best practices overview](./user-story.md).
