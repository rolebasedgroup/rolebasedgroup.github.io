---
title: "Dynamic ports and component discovery"
---

## Introduction

With `hostNetwork: true`, Pods share a node's network namespace. If every instance listens on a fixed port, two members placed on one node can collide and one can fail to start. RBG provides a port allocator that reserves a value from a configured range and injects it as an environment variable.

The allocator only supplies the value. The application must read that variable and use it in its own launch arguments; RBG does not rewrite engine configuration. This chapter therefore covers both sides: reserving the range, and changing the command to consume the injected variable.

The following excerpt shows the Helm values. Upgrade with the release's full configuration:

```yaml
controller:
  features:
    portAllocator:
      enabled: true
      strategy: random
      startPort: 20000
      portRange: 1000
```

The example range is 20000-20999. Before enabling it, coordinate with platform administrators so that the range doesn't overlap node processes, NodePorts, other workloads, or firewall restrictions. After deployment, monitor events, Pending Pods, and scheduling results for exhaustion and random collisions.

The following excerpt shows the shared Pod template `spec`:

```yaml
hostNetwork: true
dnsPolicy: ClusterFirstWithHostNet
```

## Leader allocation and Worker reference

In a Leader/Worker instance, configure the Leader to request the port and Workers to reference the Leader's value so that all members use the same dynamic port. Add the following excerpts to `leaderWorkerPattern`, retaining size, shared template, and existing patches:

```yaml
leaderTemplatePatch:
  metadata:
    annotations:
      rolebasedgroup.workloads.x-k8s.io/port-allocator: |
        {"allocations":[{"name":"dist-init","env":"DIST_INIT_PORT","scope":"PodScoped"}]}
workerTemplatePatch:
  metadata:
    annotations:
      rolebasedgroup.workloads.x-k8s.io/port-allocator: |
        {"references":[{"env":"DIST_INIT_PORT","from":"inference.leader.dist-init"}]}
```

Replace fixed port 29500 in every member's initialization arguments:

```yaml
args:
  - --dist-init-addr
  - $(RBG_LWP_LEADER_ADDRESS):$(DIST_INIT_PORT)
```

Combine this excerpt with the complete model, parallelism, and membership arguments. Kubernetes `args` uses `$(VAR)` expansion; `sh -c` uses shell `${VAR}`.

`allocations.name` identifies a logical port and `env` names its variable. `PodScoped` allocates independently per Pod; `RoleScoped` shares one value for the role's component. Independent listeners on the same node need PodScoped ports.

Although `references.from` uses the `role.component.port` format, lookup only searches the current RoleInstance and ignores the role segment. It can't reference another role. Lookup first checks the target component's first Pod's PodScoped port, then its RoleScoped port. Workers here receive their own instance's Leader initialization port, which is exactly what a distributed initialization group needs.

For scheduling, the allocator declares `containerPort` on the allocating Pod's first container and a matching `hostPort` under hostNetwork. Keep the engine as the first container and inspect the rendered Pods. Even then, an undeclared node process can occupy a port, so reread the allocated values after member replacement.

## Discover custom-component addresses and ports

With custom components, the consumer often needs both an address and a port. A consumer under `customComponentsPattern` can use this component-level annotation. It assumes a `leader` component in the same instance allocating `leader-grpc`:

```yaml
annotations:
  rolebasedgroup.workloads.x-k8s.io/component-discovery: |
    {
      "addressRefs": [{"env":"LEADER_ADDR","component":"leader","index":0}],
      "portRefs": [{"env":"LEADER_GRPC_PORT","component":"leader","portName":"leader-grpc","index":0}]
    }
```

`addressRefs` injects a target Pod's fully qualified domain name; `index` is the member index within that component, defaulting to zero. `portRefs` uses the allocation's logical name, checking the indexed PodScoped port before falling back to RoleScoped. The consumer must pass the resulting values to its own command—discovery does not configure the process for you.

Discovery stays within one instance, and a resolvable domain name does not establish readiness. Configure component Service or DNS identity, creation dependencies, and connection retries. To discover across roles, use [role Services and topology files](./pd-discovery.md).

## Validation

After applying these settings to `multi-engine` from the [multi-node instance example](./multi-node.md), verify the contract rather than only the objects:

```bash
kubectl exec multi-engine-inference-0-0 -c engine -- printenv DIST_INIT_PORT RBG_LWP_LEADER_ADDRESS
kubectl exec multi-engine-inference-0-1 -c engine -- printenv DIST_INIT_PORT RBG_LWP_LEADER_ADDRESS
kubectl get pod multi-engine-inference-0-0 -o yaml
kubectl get roleinstance multi-engine-inference-0 -o yaml
kubectl get events --sort-by=.lastTimestamp
```

Check that the members report matching initialization endpoints, that the Leader listens on the allocated value, and that declared and injected ports agree. Also test multiple instances that share nodes and member replacement. A dynamic initialization port doesn't fix collisions on other fixed engine ports such as HTTP; plan those ports separately.

For more information, see [ports and discovery practice](https://github.com/sgl-project/rbg/blob/main/doc/best-practice/en/05-port-allocation-and-service-discovery.md), [custom components](/docs/features/patterns), and [variables](/docs/reference/variables).
