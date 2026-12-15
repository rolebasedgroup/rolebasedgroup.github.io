---
id: index
title: "Best practices overview"
sidebar_label: "Overview"
slug: /
---

import BestPracticeDiagram from '@site/src/components/BestPracticeDiagram';

Use these practices if you're an inference developer or platform engineer who knows Kubernetes Pods, Services, and scheduling. Follow an example team from its first deployment to daily operations, including single-instance and multi-node deployments, multiple roles, coordination, recovery, updates, maintenance, warmup, dynamic ports, scaling, and shared caching. The examples focus on how RBG (RoleBasedGroup) features work together instead of describing every field.

The story is illustrative, not a report of measured customer results. The team has an engine image, model weights, and launch arguments, and wants to deploy and maintain the service on Kubernetes.

## Different deployments, the same role model

<BestPracticeDiagram kind="overview" />

Figure: One RBG manages the Router, Prefill, and Decode roles, each of which can scale independently. Solid arrows show request routing: Router forwards client requests to Prefill and Decode, which process input and generate output, respectively.

### Single-instance deployment

The team puts the engine in an `inference` role using `standalonePattern`: each instance is one Pod, and `replicas` sets the instance count. A Pod can request one or several GPUs; one Pod does not imply one GPU. The engine still owns its launch configuration, while RBG manages the instances.

Health probes describe engine readiness, and a normal Service provides the request entry point. The team keeps the default Stateful mode for stable identities, or chooses Stateless mode when instances are interchangeable. For more information, see [single-instance deployment](./standalone.md).

### Multi-node instance deployment

A larger model no longer fits in one machine's memory. The team changes the role to `leaderWorkerPattern`, with a Leader and Workers running one instance together. This changes the Pod composition inside an instance; increasing `replicas` still adds complete inference instances.

For two machines with eight GPUs each, `size: 2` means two Pods, while tensor parallelism can be 16. `size` is not the tensor-parallel degree. The team passes the injected Leader address, member count, and member index to the engine and checks cross-node communication. For more information, see [multi-node instance deployment](./multi-node.md).

### PD disaggregated deployment

Longer inputs require separate resource planning for Prefill (processing input and producing the initial cache) and Decode (generating output tokens). In PD (Prefill-Decode) disaggregation, one RBG contains Router, Prefill, and Decode roles. Each role has its own replica count and can independently use single-Pod or Leader/Worker instances.

The Router routes requests. RBG supplies role dependencies and discovery; the engine implements KV cache (key-value cache) transfer between Prefill and Decode. The team moves shared images, volumes, and resources into `roleTemplates` and patches role-specific launch arguments. For more information, see [PD disaggregated deployment](./pd-discovery.md).

## Operations after the first deployment

After all three deployments answer requests, the team encounters traffic growth, member failures, and image releases. The following chapters reuse `single-engine`, `multi-engine`, and `pd-inference` so that you can observe each control on a familiar deployment. Run the exercises in a test namespace. Commands use the current Kubernetes context and namespace, so check both before making changes, and stop competing autoscaling or GitOps writes while making temporary edits.

### Coordinated multi-role scaling

The first PD scale-out exposes a timing problem: Prefill receives resources quickly while Decode remains queued. The added Prefill capacity can't process requests end to end and holds GPUs while it waits for the other role. The team creates a same-name `CoordinatedPolicy` for `pd-inference`, using `scaling.maxSkew` to bound role progress and `OrderReady` to wait for the current batch to become ready. The exercise requires 16 GPUs and four RDMA allocations, with the Router unchanged. After validation, the team scales back to one instance each. For more information, see [coordinated scaling and updates](./coordination.md).

### Single-member failure, whole-instance restart

A Worker in the multi-node instance fails. The team initially expects Kubernetes to replace only the missing Pod, but the surviving Leader retains the old member's address and communication state, and the TP16 group doesn't recover. The team configures `RecreateRoleInstanceOnPodRestart` on `multi-engine`, letting RBG recreate all members of the affected instance. Backoff and a recovery budget limit repeated faults. The exercise uses 16 GPUs, and recovery interrupts service on the single instance. For more information, see [instance failure recovery](./recovery.md).

### In-place update and in-place scheduling

When the team releases an image, it wants to keep the Pod on the same node and reuse the model files, page cache, and compiled artifacts prepared there. The team enables in-place updates on `single-engine`. For supported image-only changes, the Pod and node remain unchanged and the container restarts. When replacement is necessary, `Preferred` in-place scheduling encourages the new Pod to return to the previous node. This exercise uses the original four GPUs. In-place updates still pull the new image when the node doesn't have it; image preloading belongs to [pre-deployment warmup](./warmup.md). In-place updates don't guarantee preservation of process-local or GPU-resident KV cache. For more information, see [in-place updates and scheduling](./inplace-update.md).

### Service lifecycle control

Direct deletion of a serving instance interrupts long requests. The team declares `lifecycle.preDelete` signal labels on the role. An independently deployed external handler removes the instance from the Router, waits for accepted requests, and then releases the deletion gate. The team also injects Patio into the engine Pod through `ClusterEngineRuntimeProfile` for lifecycle cooperation and metrics. The two-instance drain exercise needs eight GPUs. For more information, see [runtime integration and lifecycle hooks](./runtime-hooks.md).

### Selective scale-down of a failed instance

When one instance or its node behaves abnormally, the default scale-down order doesn't necessarily choose it. The team scales `single-engine` to three instances and uses `excluded-ordinals` to retire identity 1, confirming that only the affected instance exits and releases devices. Before the release exercise, the team restores a dense membership. The exercise requires 12 GPUs. For more information, see [selective instance retirement](./selective-retirement.md).

### Canary release

Before a new image reaches every instance, the team uses `partition: 2` so only instance 2 updates first, compares answers, errors, and latency with instances 0 and 1, then expands one step at a time. The exercise needs 12 GPUs and retains the pre-canary snapshot. If the canary fails, the team sets `paused`, stop further rollout, and restore the saved image. For more information, see [canary image release](./canary-update.md) and [release pause and rollback](./rollback.md).

## Runtime efficiency improvements

After the deployment and release process stabilizes, the team addresses startup time, port collisions, traffic-driven capacity, and repeated computation in daily operations.

### Pre-deployment warmup

With model weights on remote storage, every instance repeats the same reads, making startup time unpredictable. The team uses `RoleBasedGroupWarmup` to preload images and copy weights on target nodes before deployment, with workload Pods using the same paths. Warmup moves storage reads earlier; it doesn't eliminate model loading or distributed communication initialization. For more information, see [pre-deployment warmup](./warmup.md).

### Dynamic ports and component discovery

After enabling `hostNetwork`, members placed on the same node can fail to start because they listen on the same fixed port. The team enables the port allocator: the Leader requests a value from the configured range, Workers reference their instance's Leader value, and engine arguments consume the injected environment variable. The initialization port becomes dynamic; other fixed ports still need separate planning. For more information, see [dynamic ports and component discovery](./dynamic-port.md).

### Manual and automatic scaling

Request volume differs sharply between day and night, and manual `replicas` edits arrive late and introduce errors. The team enables the ScalingAdapter for the Decode role. KEDA and HPA can adjust replicas from running requests, and rbg-planner can estimate replicas from latency targets. You can use the two mechanisms together or separately. The team doesn't treat missing metrics as zero load. For more information, see [manual and automatic scaling](./scaling.md).

### Mooncake shared KV cache

Logs show multiple instances recomputing the same system prompts and long-document prefixes. The team deploys Mooncake Master and Store with RBG and configures SGLang HiCache to use Mooncake Store as the external cache backend. Master write counters don't prove cross-instance reuse, so the team validates the result with hit metrics and first-token latency on two instances. For more information, see [Mooncake shared KV cache](./mooncake.md).

These exercises also expose common boundaries. Coordination bounds progress, not cross-version protocol compatibility. In-place updates restart containers and don't guarantee preservation of process-local or GPU-resident KV cache. The team checks engine compatibility, request errors, and latency before calling a service healthy instead of relying only on Pod readiness.

## Additional capabilities and specialized scenarios

### Runtime integration and lifecycle hooks

As the number of models grows, the team stops copying the same Pod configuration. `roleTemplates` reuse Pod configuration within one RBG. `ClusterEngineRuntimeProfile` supplies shared sidecars, init containers, volumes, and container patches across services. The two mechanisms serve different reuse scopes.

For example, a Patio sidecar coordinates engine lifecycle and exposes metrics; an optional Wrapper adapts engine launch commands. Requests still go from Router to Engine. External handlers own traffic removal and cache persistence. For more information, see [runtime integration](./runtime-hooks.md).

### Workload patterns and scheduling constraints

Use `customComponentsPattern` for differently named components within an instance, with component discovery, creation ordering, and deletion ordering. Use Gang scheduling when a distributed instance needs resources as a group, and exclusive topology or affinity when interconnect placement matters. RDMA (Remote Direct Memory Access) devices and GPU drivers are cluster dependencies; RBG does not replace device plugins or network configuration.

For more information, see [patterns](/docs/features/patterns), [Gang scheduling](/docs/features/gang-scheduling), [exclusive topology](/docs/features/exclusive-topology), and [ports and component discovery](./dynamic-port.md).

### Pre-production validation

The team tests creation, scale-out, member failure, canary rollout, rollback, and deletion, recording controller and engine latency separately. KWOK can simulate large Pod populations for orchestration tests. Real model, GPU, network, and cache performance still require real resources. For more information, see [validation and checklist](./validation.md).

The following chapters use `workloads.x-k8s.io/v1alpha2`. Images and models from upstream examples illustrate configuration, not universal engine compatibility. Before you apply these examples, check installed CRDs, controller and engine versions, and device resources. Each chapter distinguishes complete manifests from excerpts and provides validation steps and references.
