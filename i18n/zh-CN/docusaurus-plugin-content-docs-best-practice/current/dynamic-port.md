---
title: "动态端口与组件发现"
---

## 前言

使用 `hostNetwork: true` 时，Pod 共用节点的网络空间。如果每个实例都监听固定端口，同一节点上的两个成员会发生端口冲突，其中一个可能启动失败。RBG 提供端口分配器，从配置范围内保留一个值，并注入为容器环境变量。

分配器只提供值。应用必须读取这个变量，并把它用于自己的启动参数；RBG 不会改写引擎内部配置。先预留端口范围，再修改启动命令来使用注入变量。

以下是 Helm values 节选。使用对应 release 的完整配置升级：

```yaml
controller:
  features:
    portAllocator:
      enabled: true
      strategy: random
      startPort: 20000
      portRange: 1000
```

该示例范围为 20000-20999。启用前先与平台管理员确认，这个范围不与节点进程、NodePort、其他工作负载端口和防火墙规则重叠。部署后通过事件、Pending 状态和调度结果观察端口耗尽及随机碰撞。

以下是公共 Pod 模板 `spec` 节选：

```yaml
hostNetwork: true
dnsPolicy: ClusterFirstWithHostNet
```

## Leader 申请与 Worker 引用

在 Leader/Worker 实例中，配置 Leader 申请端口、Worker 引用 Leader 的值，使所有成员使用同一个动态端口。将以下配置添加到 `leaderWorkerPattern`，保留已有 `size`、公共模板和差异 patch：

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

将所有成员启动参数中固定的 29500 替换为：

```yaml
args:
  - --dist-init-addr
  - $(RBG_LWP_LEADER_ADDRESS):$(DIST_INIT_PORT)
```

此为参数节选，必须与完整模型、并行及成员参数组合。直接用 Kubernetes `args` 时使用 `$(VAR)`；如果通过 `sh -c`，则使用 shell 的 `${VAR}`。

`allocations.name` 是逻辑端口名，`env` 是变量名。`PodScoped` 为各 Pod 独立分配，`RoleScoped` 为同角色组件共享一个值。多 Pod 在同节点分别监听时应选择 `PodScoped`。

虽然 `references.from` 使用 `角色名.组件名.端口名` 格式，查找只发生在当前 RoleInstance 内。角色名段不参与查找，也不能据此跨角色引用。查找先看目标组件第一个 Pod 的 PodScoped 端口，再回退到 RoleScoped 值。本例中所有 Worker 使用本实例 Leader 的初始化端口，这正是一个分布式初始化组需要的行为。

为了参与调度，分配器会在申请端口的 Pod 第一个容器中声明 `containerPort`；`hostNetwork` 下还会声明相同的 `hostPort`。将引擎设为第一个容器，并核对实际渲染出的 Pod。即便如此，其他未声明的节点进程仍可能占用端口；成员重建后应重新读取分配值。

## 自定义组件地址与端口发现

使用自定义组件时，消费者往往同时需要地址和端口。`customComponentsPattern` 下的消费者组件可以使用以下组件级注解。它假设同实例中存在 `leader` 组件，并申请了名为 `leader-grpc` 的端口：

```yaml
annotations:
  rolebasedgroup.workloads.x-k8s.io/component-discovery: |
    {
      "addressRefs": [{"env":"LEADER_ADDR","component":"leader","index":0}],
      "portRefs": [{"env":"LEADER_GRPC_PORT","component":"leader","portName":"leader-grpc","index":0}]
    }
```

`addressRefs` 注入目标 Pod 的完整域名；`index` 是组件内的成员索引，默认 0。`portRefs` 使用分配时的逻辑端口名，按成员索引查 PodScoped 端口，再回退到 RoleScoped。地址和端口需要由消费者主动传入自己的启动命令，发现机制不会替你配置进程。

组件发现限定在同一实例内，域名能解析也不代表目标已经就绪。需要配置正确的组件 Service 或 DNS 身份、创建依赖和连接重试。跨角色发现仍使用[角色 Service 与拓扑文件](./pd-discovery.md)。

## 验证

对[多机实例部署](./multi-node.md)中的 `multi-engine` 应用相同动态端口配置后，验证的是成员之间的约定，而不只是对象是否存在：

```bash
kubectl exec multi-engine-inference-0-0 -c engine -- printenv DIST_INIT_PORT RBG_LWP_LEADER_ADDRESS
kubectl exec multi-engine-inference-0-1 -c engine -- printenv DIST_INIT_PORT RBG_LWP_LEADER_ADDRESS
kubectl get pod multi-engine-inference-0-0 -o yaml
kubectl get roleinstance multi-engine-inference-0 -o yaml
kubectl get events --sort-by=.lastTimestamp
```

确认 Leader 和 Worker 引用同一初始化入口、Leader 监听分配值，以及 Pod 端口声明与注入一致。还要测试多个实例共用节点和成员重建。初始化端口动态化不解决引擎 HTTP 端口等其他固定监听端口的冲突，这些端口仍需单独规划。

更多信息见[端口与发现实践](https://github.com/sgl-project/rbg/blob/main/doc/best-practice/zh/05-port-allocation-and-service-discovery.md)、[自定义组件](/zh-CN/docs/features/patterns)、[变量参考](/zh-CN/docs/reference/variables)。
