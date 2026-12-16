---
title: "PD 分离部署"
---

import BestPracticeDiagram from '@site/src/components/BestPracticeDiagram';

## 前言

单角色示例把一个引擎当作一个实例，长提示词和长输出则对引擎产生不同的压力。Prefill 处理输入并准备 KV 缓存（键值缓存），Decode 使用这份缓存逐个生成输出 token。PD（Prefill-Decode）分离把两类职责拆成不同角色，便于分别扩容和配置资源。

Router 接收客户端请求，把 prefill 部分转给 Prefill，再把生成阶段路由给 Decode。Prefill 与 Decode 通过 Mooncake 使用 RDMA（远程直接内存访问）传输 KV 缓存。部署清单同时定义每个角色运行什么、组件如何互相发现，以及组件按什么顺序启动。

本例使用 DeepSeek V4.1 Flash，配置如下：

- Prefill：一个实例、一个 Pod、4 张 GPU、TP4；
- Decode：一个实例、一个 Pod、4 张 GPU、TP4；
- Router：一个仅需 CPU 的 Pod；
- 引擎合计使用 8 张 GPU，因为它们是两个独立的 TP4 组。

两类引擎都在 8999 提供 HTTP 接口。Prefill 额外暴露 bootstrap 端口 8998，用于 KV 缓存传输初始化；Router 在 8000 接收客户端请求。

## 准备工作

这个部署比单角色示例依赖更多外部条件，应用前逐项确认：

- 安装 NVIDIA GPU 和 RDMA 设备插件。
- 在业务命名空间创建名为 `model-demo-fluid` 的持久卷声明（PVC）。挂载后，两类引擎必须读取同一份 `/mnt/readonly/deepseek-ai-deepseek-v4.1-flash/main` 权重。如果两个引擎分布在不同节点，存储还要支持跨节点的并发只读访问。
- 选择支持 DeepSeek V4.1 Flash、PD 分离、Mooncake 和清单中参数的 GPU 版 SGLang 镜像。
- 按组合部署核算 GPU 显存、CPU、节点内存和网络容量。

`SGLANG_GPU_IMAGE` 只是占位符。两处 `RDMA_DEVICE_LIST` 需替换为引擎 Pod 内可见的 RDMA 设备名列表，以逗号分隔。本例为每个引擎申请 `rdma/hca: "1"`；改用你的设备插件实际发布的资源名。另外，`--trust-remote-code` 允许执行模型附带的代码，只搭配可信的权重和模型代码。

<BestPracticeDiagram kind="pd" />

图：Prefill、Decode 各包含一个 Pod，使用 4 张 GPU 和 TP4。实线表示经过 Router 的请求路径，虚线表示引擎间通过 Mooncake 使用 RDMA 传输 KV 缓存。卡片标注与清单中的 HTTP、bootstrap 和 Router 端口一致。

完整清单中的 RBG 和请求入口 Service 均命名为 `pd-inference`。按实际环境替换镜像、RDMA 设备列表和 PVC 名称后，保存为 `pd-inference.yaml`。

```yaml
apiVersion: workloads.x-k8s.io/v1alpha2
kind: RoleBasedGroup
metadata:
  name: pd-inference
spec:
  roleTemplates:
    - name: pd-engine
      template:
        spec:
          containers:
            - name: engine
              image: SGLANG_GPU_IMAGE
              command: [python3, -m, sglang.launch_server]
              ports:
                - {name: http, containerPort: 8999}
              env:
                - name: POD_IP
                  valueFrom:
                    fieldRef:
                      fieldPath: status.podIP
              resources:
                requests: {nvidia.com/gpu: "4", rdma/hca: "1"}
                limits: {nvidia.com/gpu: "4", rdma/hca: "1"}
              startupProbe:
                httpGet: {path: /health, port: http}
                periodSeconds: 10
                failureThreshold: 180
              readinessProbe:
                httpGet: {path: /health, port: http}
                periodSeconds: 10
                timeoutSeconds: 5
              volumeMounts:
                - name: models
                  mountPath: /mnt/readonly
                  readOnly: true
                - name: dshm
                  mountPath: /dev/shm
          volumes:
            - name: models
              persistentVolumeClaim:
                claimName: model-demo-fluid
            - name: dshm
              emptyDir:
                medium: Memory
                sizeLimit: 64Gi
  roles:
    - name: prefill
      replicas: 1
      servicePorts:
        - {name: http, port: 8999, targetPort: 8999}
        - {name: bootstrap, port: 8998, targetPort: 8998}
      standalonePattern:
        templateRef:
          name: pd-engine
          patch:
            spec:
              containers:
                - name: engine
                  ports:
                    - {name: http, containerPort: 8999}
                    - {name: bootstrap, containerPort: 8998}
                  args:
                    - --model-path=/mnt/readonly/deepseek-ai-deepseek-v4.1-flash/main
                    - --served-model-name=deepseek-v4.1-flash
                    - --host=0.0.0.0
                    - --port=8999
                    - --tp-size=4
                    - --trust-remote-code
                    - --enable-metrics
                    - --enable-cache-report
                    - --disaggregation-mode=prefill
                    - --disaggregation-transfer-backend=mooncake
                    - --disaggregation-ib-device=RDMA_DEVICE_LIST
    - name: decode
      replicas: 1
      servicePorts:
        - {name: http, port: 8999, targetPort: 8999}
      standalonePattern:
        templateRef:
          name: pd-engine
          patch:
            spec:
              containers:
                - name: engine
                  args:
                    - --model-path=/mnt/readonly/deepseek-ai-deepseek-v4.1-flash/main
                    - --served-model-name=deepseek-v4.1-flash
                    - --host=0.0.0.0
                    - --port=8999
                    - --tp-size=4
                    - --trust-remote-code
                    - --enable-metrics
                    - --enable-cache-report
                    - --disaggregation-mode=decode
                    - --disaggregation-transfer-backend=mooncake
                    - --disaggregation-ib-device=RDMA_DEVICE_LIST
    - name: router
      replicas: 1
      dependencies: [prefill, decode]
      servicePorts:
        - {name: http, port: 8000, targetPort: 8000}
      standalonePattern:
        template:
          spec:
            containers:
              - name: router
                image: registry-cn-hangzhou.ack.aliyuncs.com/dev/sglang-router:v0.2.4
                command: [python3, -m, sglang_router.launch_router]
                args:
                  - --pd-disaggregation
                  - --prefill
                  - http://s-pd-inference-prefill:8999
                  - "8998"
                  - --decode
                  - http://s-pd-inference-decode:8999
                  - --policy
                  - cache_aware
                  - --host
                  - 0.0.0.0
                  - --port
                  - "8000"
                ports:
                  - {name: http, containerPort: 8000}
                resources:
                  requests: {cpu: "8", memory: 16Gi}
                  limits: {cpu: "16", memory: 32Gi}
                readinessProbe:
                  httpGet: {path: /health, port: http}
                  periodSeconds: 10
                  timeoutSeconds: 5
                  failureThreshold: 60
---
apiVersion: v1
kind: Service
metadata:
  name: pd-inference
spec:
  type: ClusterIP
  selector:
    rbg.workloads.x-k8s.io/group-name: pd-inference
    rbg.workloads.x-k8s.io/role-name: router
  ports:
    - {name: http, port: 8000, targetPort: http}
```

应用清单前，确认两处配置。引擎使用 SGLang 默认的 bootstrap 端口 8998。如果镜像改变这个端口，同步修改 Prefill 的引擎配置、容器端口、`servicePorts` 和 Router 的 bootstrap 参数，使组件使用相同的 KV 缓存初始化地址。每个引擎 Pod 还有 64 GiB 内存型 `/dev/shm` 和约 30 分钟启动探测窗口；这两个值都是示例预算，根据实测内存使用和启动时间调整。

## 首次创建顺序与角色依赖

以下 Router 角色节选省略 Pod 模板：

```yaml
name: router
replicas: 1
dependencies: [prefill, decode]
```

该依赖让 RBG 在 Prefill 和 Decode 就绪后创建 Router。如果 Router 在后端加载模型前启动，健康检查或请求转发可能失败。

依赖只描述首次创建顺序。它不会重启已经存在的 Router，也不会在扩容后刷新其后端名单。有些引擎的注册方向相反，要求 Worker 主动向 Router 注册；这时应按引擎协议选择依赖方向，并避免循环依赖。

## 地址发现与请求入口

RBG 会为每个角色创建 `s-<rbg-name>-<role-name>` Headless Service。本例的每个引擎角色只有一个实例，因此 Router 可以使用稳定的角色地址：`http://s-pd-inference-prefill:8999`，随后指定 bootstrap 端口 `8998`；Decode 地址是 `http://s-pd-inference-decode:8999`。Prefill URL 后面的数字是 bootstrap 端口，不是实例数。

单 Pod Stateful 实例还有自己的地址，例如 `pd-inference-prefill-0.s-pd-inference-prefill`；从其他命名空间访问时需要补全命名空间和集群域。多 Pod 实例的 Leader 地址还会包含组件序号，例如 `pd-inference-prefill-0-0.s-pd-inference-prefill`。

Router 的发现方式取决于后端数量是否变化：

- 固定少量后端：按照引擎示例显式配置成员地址。
- 会扩缩容的后端：让 Router 通过支持的动态发现、注册机制或拓扑文件更新成员列表；Headless Service 的多个 DNS 结果本身不保证 Router 持续刷新。
- RBG 的 Stateful 原生角色：可读取挂载的 `/etc/rbg/config.yaml`，其中端口来自角色 `servicePorts`。文件更新后仍需要消费者重新读取。

Headless Service 可能发布尚未就绪的成员地址，因此 DNS 解析成功并不代表引擎可以服务或传输 KV 缓存。普通客户端 Service 只选择 Router，让负责请求路由的组件保持唯一入口。

## 使用 RoleTemplate 复用公共配置

Prefill 与 Decode 的差异主要在启动参数，镜像、资源、探针和卷基本相同。如果把两个 Pod 模板都完整写一遍，之后每次修改都要重复一次。完整清单因此定义了共享的 `pd-engine` RoleTemplate，两个角色通过 `standalonePattern.templateRef.name` 引用它。各自的 patch 提供完整启动参数，并设置自己的 `--disaggregation-mode`；Prefill 还额外增加 bootstrap 容器端口。Router 使用独立 Pod 模板，因为它不需要引擎的 GPU 申请。

Patch 按以下规则合并：`template` 与 `templateRef` 互斥；Strategic Merge Patch 按容器 `name` 合并，Map 会递归合并，但 `args`、`command` 这类列表是整体替换，不是追加。这就是每个角色都要给出完整参数的原因。Leader/Worker 角色的合并顺序为公共模板 → `templateRef.patch` → `leaderTemplatePatch` / `workerTemplatePatch`。

## 验证与排查

在已准备好前置资源的测试命名空间应用清单，并依次检查三个角色：

```bash
kubectl apply -f pd-inference.yaml
kubectl get pods -l rbg.workloads.x-k8s.io/group-name=pd-inference -o wide
kubectl get svc s-pd-inference-prefill s-pd-inference-decode
kubectl get configmap pd-inference -o yaml
kubectl get pod pd-inference-prefill-0 -o yaml
kubectl get pod pd-inference-decode-0 -o yaml
kubectl logs pd-inference-prefill-0 -c engine --tail=100
kubectl logs pd-inference-decode-0 -c engine --tail=100
kubectl logs pd-inference-router-0 -c router --tail=100
kubectl port-forward service/pd-inference 8000:8000
```

保持 `port-forward` 运行，另开一个终端，使用引擎配置的对外模型名，通过 Router 发送请求：

```bash
curl -fsS http://127.0.0.1:8000/health
curl -fsS http://127.0.0.1:8000/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{"model":"deepseek-v4.1-flash","messages":[{"role":"user","content":"请用一句话介绍 Kubernetes。"}],"max_tokens":64}'
```

检查部署的以下方面：

- 资源：Prefill、Decode 各有一个 Pod，每个 Pod 分配 4 张 GPU 和 RDMA 资源、初始化 TP4，并能读取同一份权重。
- 端口：Router 使用 Prefill HTTP 8999 加 bootstrap 8998、Decode HTTP 8999，以及客户端入口 8000。
- 运行时：引擎日志确认 Mooncake 传输成功。仅有 DNS 解析成功不足以说明缓存传输可用。

扩容后发送请求，确认新增实例接到流量。RBG 的期望副本数变大，本身不能证明 Router 已刷新后端列表。

最后，在依赖这套部署前演练恢复。本例使用的 Mooncake 接法中，Decode 重启后需要同步重启 Prefill，以清除旧映射。跨角色恢复需要针对你部署的引擎版本设计和验证；RBG 的首次创建依赖和实例内部恢复不会自动完成这项协调。

更多信息见[上游推理部署](https://github.com/sgl-project/rbg/blob/main/doc/best-practice/zh/01-deploy-inference-service.md)、[RoleTemplate 实践](https://github.com/sgl-project/rbg/blob/main/doc/best-practice/zh/02-using-role-templates.md)、[角色依赖](/zh-CN/docs/features/role-dependencies)。
