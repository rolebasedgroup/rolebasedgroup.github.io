---
title: "Single-instance deployment"
---

import BestPracticeDiagram from '@site/src/components/BestPracticeDiagram';

## Introduction

This example deploys one SGLang engine that serves DeepSeek V4.1 Flash from a single node. The engine runs in one Pod and requests four GPUs from Kubernetes because the model uses tensor parallelism (TP) of four.

In RBG, an *instance* is a complete, self-contained engine, not a GPU or container. In this example, each instance contains one Pod. If you change `replicas` from 1 to 2, Kubernetes starts a second, independent engine with its own four GPUs instead of adding GPUs to the existing engine. Use this distinction when calculating resources for single-instance and multi-node deployments.

## Prerequisites

The manifest doesn't create GPUs, weights, or a working engine image. Prepare the following prerequisites:

- Follow [installation](/docs/install) and confirm the RBG controller is running.
- Use a node with at least four available NVIDIA GPUs and the GPU device plugin.
- Create a PersistentVolumeClaim (PVC) named `model-demo-fluid` in the workload namespace. After you mount the PVC, verify that the weights are available at `/mnt/readonly/deepseek-ai-deepseek-v4.1-flash/main`.
- Choose a GPU SGLang image that supports DeepSeek V4.1 Flash and the weight precision you plan to serve.

`SGLANG_GPU_IMAGE` in the manifest is a placeholder, not an image reference Kubernetes can pull. If your prepared model PVC has a different name, change `claimName` too.

Check capacity before you apply the manifest. The node needs enough GPU memory for both the weights and the runtime allocations that SGLang makes during serving, plus CPU and node memory for the engine itself. If a Pod starts and then exits during model loading, check capacity and compatibility before changing RBG fields.

## Role, Pod, and request entry point

The manifest separates the following responsibilities:

- The `RoleBasedGroup` describes the `inference` role: which Pod template instances use, how many instances exist, and which ports the role owns.
- The Pod template describes one engine: its image, launch arguments, GPUs, health checks, and model storage.
- The normal Kubernetes `Service` gives clients a stable address on port 8999. RBG also creates a Headless Service for internal discovery, so client traffic and internal discovery don't share one Service.

<BestPracticeDiagram kind="standalone" />

Figure: One instance contains one Pod with four GPUs and TP4. Solid arrows show the managed resource hierarchy; dashed arrows show requests to port 8999. The Headless Service used for internal discovery is separate from the client-facing ClusterIP Service.

```yaml
apiVersion: workloads.x-k8s.io/v1alpha2
kind: RoleBasedGroup
metadata:
  name: single-engine
spec:
  roles:
    - name: inference
      replicas: 1
      servicePorts:
        - name: http
          port: 8999
          targetPort: 8999
      standalonePattern:
        template:
          spec:
            containers:
              - name: engine
                image: SGLANG_GPU_IMAGE
                command: [python3, -m, sglang.launch_server]
                args:
                  - --model-path=/mnt/readonly/deepseek-ai-deepseek-v4.1-flash/main
                  - --served-model-name=deepseek-v4.1-flash
                  - --host=0.0.0.0
                  - --port=8999
                  - --tp-size=4
                  - --trust-remote-code
                ports:
                  - name: http
                    containerPort: 8999
                resources:
                  requests:
                    nvidia.com/gpu: "4"
                  limits:
                    nvidia.com/gpu: "4"
                startupProbe:
                  httpGet: {path: /health, port: http}
                  periodSeconds: 10
                  failureThreshold: 180
                readinessProbe:
                  httpGet: {path: /health, port: http}
                  periodSeconds: 10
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
---
apiVersion: v1
kind: Service
metadata:
  name: single-engine
spec:
  selector:
    rbg.workloads.x-k8s.io/group-name: single-engine
    rbg.workloads.x-k8s.io/role-name: inference
  ports:
    - name: http
      port: 8999
      targetPort: http
```

### Replicas and instance count

`replicas: 1` creates one instance, and `standalonePattern` keeps that instance to a single Pod. The Pod requests four GPUs through `nvidia.com/gpu`, matching `--tp-size=4`, so the arithmetic is:

```text
1 instance × 1 Pod per instance × 4 GPUs = 4 GPUs
```

If you later set `replicas: 2`, two engines each need four GPUs, for eight in total. `--served-model-name` is separate from the RBG resource name: it sets the model name clients must put in their requests, here `deepseek-v4.1-flash`.

### Request path

`servicePorts` declares the ports managed for the role. The normal Service receives client requests on port 8999 and forwards them to the engine's HTTP port. RBG also creates the `s-single-engine-inference` Headless Service automatically; internal components can use it to discover role addresses without depending on the client-facing Service.

### Startup and readiness

SGLang can spend several minutes reading weights and initializing its four-GPU execution group. The startup probe polls `/health` every 10 seconds and provides about 30 minutes in total. This example budget isn't a recommendation; measure your own startup time and add a safety margin.

The readiness probe also calls `/health`, but it answers a different question. A Pod showing `Running` only means that the engine process started. Until the readiness probe succeeds, the normal Service doesn't route client traffic to the Pod. As a result, a Pod can be green in `kubectl get pods` while the Service has no endpoints.

### Storage and trust boundary

The manifest mounts the model volume read-only and uses a 64 GiB memory-backed `/dev/shm` volume. Include that limit when planning node memory, and adjust it to what your engine needs. `--trust-remote-code` lets code shipped with the model run in the engine, so use it only with weights and model code from a source that you trust.

## Instance identity

By default, RBG uses Stateful mode, so instances keep stable names such as `single-engine-inference-0`. Stable ordinals let you inspect one engine, drain it, or replace it deliberately. Stateless mode instead treats instances as interchangeable and does not preserve numeric identity.

For a first deployment, keep the default. Identity affects how the operational chapters address instances, and switching it is a deployment-design change rather than an everyday scaling adjustment. The following snippet shows the role-level setting:

```yaml
annotations:
  rbg.workloads.x-k8s.io/role-instance-pattern: Stateful
```

Stable identity refers to names and replacement order, not application data. Model files or other data that must survive replacement still need their own storage configuration.

## Validation

Save the complete manifest as `single-engine.yaml` and apply it in a test namespace. Inspect the object hierarchy and the engine:

```bash
kubectl apply -f single-engine.yaml
kubectl get rbg single-engine
kubectl get roleinstanceset single-engine-inference
kubectl get roleinstance -l rbg.workloads.x-k8s.io/group-name=single-engine
kubectl get pods -l rbg.workloads.x-k8s.io/group-name=single-engine -o wide
kubectl logs single-engine-inference-0 -c engine --tail=100
kubectl port-forward service/single-engine 8999:8999
```

Keep `port-forward` running. In a second terminal, check health and serving with the model name configured by `--served-model-name`:

```bash
curl -fsS http://127.0.0.1:8999/health
curl -fsS http://127.0.0.1:8999/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{"model":"deepseek-v4.1-flash","messages":[{"role":"user","content":"Describe Kubernetes in one sentence."}],"max_tokens":256,"temperature":0}'
```

Confirm that the Pod received four GPUs and that the engine initialized TP4 in its logs. If the Service has no ready endpoints, troubleshoot the engine before editing RBG fields:

1. Read `kubectl logs single-engine-inference-0 -c engine` for weight-loading, model, or GPU errors.
2. Confirm the image supports this model, the chosen precision, and four-GPU execution.
3. Check startup and readiness probe events and failure counts.
4. Confirm GPU and memory allocation on the chosen node.
5. Verify the Service selector matches the RBG group and role labels.

For more information, see [instances](/docs/features/instance), [single-node SGLang](/docs/examples/single-node/sglang-single), and [single-node vLLM](/docs/examples/single-node/vllm-single).
