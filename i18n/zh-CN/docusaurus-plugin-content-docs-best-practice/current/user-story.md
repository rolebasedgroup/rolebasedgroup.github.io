---
id: index
title: "最佳实践导读"
sidebar_label: "导读"
slug: /
---

import BestPracticeDiagram from '@site/src/components/BestPracticeDiagram';

如果你熟悉 Kubernetes Pod、Service 和调度，可以使用这组最佳实践。跟随示例团队从首次部署走到日常运维，了解 RBG（RoleBasedGroup）如何支持单实例、多机实例、多角色、协同、恢复、更新、维护、预热、动态端口、扩缩容和共享缓存。重点介绍这些能力如何协作，而不是逐个罗列字段。

示例团队的部署和运维过程用于串联场景，不代表某个用户的实测结果。团队已经拿到推理引擎的镜像、模型权重和启动参数，希望把服务部署到 Kubernetes，并持续维护它。

## 不同部署场景，使用同一套角色模型

<BestPracticeDiagram kind="overview" />

图：同一个 RBG 管理 Router、Prefill 和 Decode 三个角色，各角色可独立扩缩容。实线箭头表示请求路由：客户端请求经 Router 分发给 Prefill 和 Decode，两者分别处理输入和生成输出。

### 单实例部署

最初，模型能在一台机器上运行。团队把引擎放入 `inference` 角色，使用 `standalonePattern`：一个实例就是一个 Pod，`replicas` 决定实例数。Pod 可以申请一张或多张 GPU，单 Pod 并不意味着单卡。模型启动参数仍由引擎决定，RBG 负责管理实例集合。

团队给引擎配置健康探针，并创建普通 Service 接收请求。默认 Stateful 模式提供稳定序号；实例可互相替代时选择 Stateless 模式。更多信息见[单实例部署](./standalone.md)。

### 多机实例部署

模型变大后，单台机器的显存不足。团队把该角色换成 `leaderWorkerPattern`，让 Leader 和 Worker 共同运行一个实例。这里的变化是实例内部从一个 Pod 变成多个 Pod，增加 `replicas` 则仍然是增加完整推理实例。

例如两台机器各提供八张 GPU：`size: 2` 表示两个 Pod，张量并行度可以设为 16，不能直接把 `size` 当成并行度。团队把 RBG 注入的 Leader 地址、成员总数和成员序号传给引擎，并检查跨节点通信。更多信息见[多机实例部署](./multi-node.md)。

### PD 分离部署

长输入增多后，团队需要分别规划 Prefill（处理输入、计算初始缓存）和 Decode（逐 token 生成输出）的资源。采用 PD（Prefill-Decode）分离后，一个 RBG 包含 Router、Prefill、Decode 三个角色。角色可以独立设置副本数，内部又可以分别选择单 Pod 或 Leader/Worker 形态。

Router 负责请求路由，RBG 提供角色依赖与地址发现；引擎负责 Prefill 与 Decode 间的 KV 缓存（键值缓存）传输。团队将共享镜像、卷和资源放进 `roleTemplates`，角色只覆盖启动参数等差异。更多信息见[PD 分离部署](./pd-discovery.md)。

## 部署后的运维问题

三个部署都能处理请求后，团队继续处理流量增长、成员故障和版本发布。后续章节复用 `single-engine`、`multi-engine` 和 `pd-inference`，让你在熟悉的部署上观察每种控制方式。所有演练都在测试命名空间进行；命令使用当前 Kubernetes context 和命名空间，修改前先核对两者，临时修改期间也停止会竞争写入的自动扩缩容或 GitOps。

### 多角色协同扩容

PD 服务第一次扩容时，Prefill 先获得资源，Decode 仍在排队。新增的 Prefill 实例不能端到端处理请求，只会占用 GPU 等待另一侧。团队为 `pd-inference` 创建同名 `CoordinatedPolicy`，用 `scaling.maxSkew` 限制两类角色的进度差，用 `OrderReady` 等待当前批次就绪。演练需要 16 张 GPU 和四份 RDMA 资源，Router 保持一个；结束后再缩回各一个实例。更多信息见[角色协同扩容与更新](./coordination.md)。

### 单成员故障与整实例重启

多机实例中的一个 Worker 被删除后，存活的 Leader 仍持有旧成员的地址和通信状态，TP16 组无法恢复。团队在 `multi-engine` 上配置 `RecreateRoleInstanceOnPodRestart`，让 RBG 重建整个实例的所有成员，并用退避和恢复预算限制连续故障。演练保留 16 张 GPU，单实例恢复期间服务会中断。更多信息见[实例故障恢复](./recovery.md)。

### 原地更新和原地调度

发布新镜像时，团队希望 Pod 留在原节点，并复用节点上已准备的模型文件、页缓存和编译产物。团队在 `single-engine` 上启用原地更新：支持的纯镜像变更保持 Pod 和节点不变，只重启容器；必须替换时使用 `Preferred` 原地调度，让新 Pod 尽量回到原节点。这个演练只需要原有 4 张 GPU。需要说明的是，原地更新不会跳过新镜像的拉取，节点上没有该镜像时仍需下载；镜像预拉取应交给[部署前预热](./warmup.md)处理。团队也记录了边界：原地更新不保证保留进程内或 GPU 显存中的 KV 缓存。更多信息见[原地更新与调度](./inplace-update.md)。

### 服务生命周期控制

直接删除服务实例会中断长请求。团队在角色上声明 `lifecycle.preDelete` 信号标签，由独立部署的外部处理程序负责从 Router 摘流、等待已接收请求完成，再解除删除等待。团队还通过 `ClusterEngineRuntimeProfile` 把 Patio 注入引擎 Pod，用于生命周期协作和指标。双实例排空演练需要 8 张 GPU。更多信息见[运行时集成与生命周期钩子](./runtime-hooks.md)。

### 故障服务指定缩容

某个实例或其节点行为异常时，默认缩容顺序不一定会选它。团队把 `single-engine` 扩到三个实例，用 `excluded-ordinals` 指定下线身份 1，并确认只有受影响实例退出、设备释放。进入发布演练前，团队先恢复连续成员集合。演练需要 12 张 GPU。更多信息见[指定实例下线](./selective-retirement.md)。

### 灰度发布

发布新镜像时，团队先用 `partition: 2` 只让实例 2 更新，将回答、错误和延迟与实例 0、1 对比，通过后再逐步扩大。演练需要 12 张 GPU，并保留灰度前快照。如果灰度失败，团队设置 `paused` 停止后续更新，并恢复保存的镜像。更多信息见[镜像灰度发布](./canary-update.md)和[发布暂停与回滚](./rollback.md)。

## 运行效率优化

基础部署和发布流程稳定后，团队继续优化启动时间、端口冲突、流量驱动的容量和重复计算。

### 部署前预热

模型放在远端存储时，每个实例都要重新读取权重，启动时间不可控。团队用 `RoleBasedGroupWarmup` 在目标节点上提前拉取镜像和复制权重，并让业务 Pod 使用同一路径。预热把存储读取提前，但不消除模型加载和分布式通信初始化。更多信息见[部署前预热](./warmup.md)。

### 动态端口与组件发现

使用 `hostNetwork` 后，多个成员落在同一节点时会因为固定监听端口冲突而启动失败。团队启用端口分配器：Leader 从配置范围申请端口，Worker 引用本实例 Leader 的结果，引擎参数改用注入的环境变量。动态化的是初始化端口，其他固定端口仍需单独规划。更多信息见[动态端口与组件发现](./dynamic-port.md)。

### 手动与自动扩缩容

白天和夜间的请求量差异明显，人工修改 `replicas` 既滞后也容易误操作。团队为 Decode 角色启用 ScalingAdapter。KEDA 和 HPA 可以按运行请求数调整副本，rbg-planner 可以按延迟目标估计副本；两种机制可以同时使用，也可以单独使用。指标失联不会被当作零负载。更多信息见[手动与自动扩缩容](./scaling.md)。

### Mooncake 共享 KV 缓存

日志显示，多个实例经常重复计算同样的系统提示和长文档前缀。团队用 RBG 部署 Mooncake Master 和 Store，并让 SGLang HiCache 使用 Mooncake Store 作为外部缓存后端。Master 的写入计数不能证明跨实例复用，团队仍通过两个实例的命中指标和首 token 延迟验证效果。更多信息见[Mooncake 共享 KV 缓存](./mooncake.md)。

这些练习也展示了共同边界：协同策略限制的是进度差，不保证跨版本协议兼容；原地更新重启容器，不保证保留进程内或 GPU 显存中的 KV 缓存。判断服务是否健康时，同时检查引擎协议、请求错误率和延迟，不能只根据 Pod Ready 下结论。

## 辅助能力与特定场景支持

### 运行时集成与生命周期钩子

团队维护多个模型后，不再反复复制相同的 Pod 配置。`roleTemplates` 复用一个 RBG 内的 Pod 配置；`ClusterEngineRuntimeProfile` 在集群范围提供公共 sidecar、初始化容器、卷和容器补丁。前者减少模型角色之间的重复，后者供多个服务引用公共运行时配置。

例如 Patio 作为辅助容器协调引擎生命周期、提供指标；可选 Wrapper 适配引擎启动命令。推理流量仍从 Router 到 Engine，摘流与缓存保存动作由相应外部程序执行。更多信息见[运行时集成](./runtime-hooks.md)。

### 工作负载形态与调度约束

如果一个实例内有多个不同职责的组件，团队可以使用 `customComponentsPattern`，配置组件发现和创建、删除顺序。多 Pod 分布式实例需要一起获得资源时，配合 Gang 调度；模型对互联域或节点拓扑敏感时，配置独占拓扑与亲和性。RDMA（Remote Direct Memory Access，远程直接内存访问）设备和 GPU 驱动需要由集群提供，RBG 不代替设备插件或网络配置。

更多信息见[工作负载形态](/zh-CN/docs/features/patterns)、[Gang 调度](/zh-CN/docs/features/gang-scheduling)、[独占拓扑](/zh-CN/docs/features/exclusive-topology)和[动态端口与组件发现](./dynamic-port.md)。

### 上线前验证

团队在测试集群验证创建、扩容、成员故障、灰度、回滚和删除，记录控制器延迟与引擎延迟。大规模编排可用 KWOK 模拟 Pod；真实模型、GPU、网络和缓存性能仍需真实资源压测。更多信息见[规模化验证与检查清单](./validation.md)。

后续实践中的配置均使用 `workloads.x-k8s.io/v1alpha2`。示例镜像和模型沿用上游资料用于说明配置，不表示任意引擎版本都兼容。应用示例前，核对已安装的 CRD、控制器、引擎版本及设备资源。各章区分完整清单与配置节选，并给出进一步阅读和验证方式。
