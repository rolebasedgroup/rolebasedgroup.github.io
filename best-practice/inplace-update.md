---
title: "In-place updates and scheduling"
---

import BestPracticeDiagram from '@site/src/components/BestPracticeDiagram';

## Introduction

Continue from [single-node deployment](./standalone.md): `single-engine`, role `inference`, one four-GPU TP4 Pod, DeepSeek V4.1 Flash, and HTTP 8999. This chapter changes only the engine image; the command, arguments, model PVC, volumes, probes, and resource requests stay the same. Use a test namespace and a second GPU SGLang image already checked against the same model and hardware.

An in-place update lets the engine reuse artifacts stored on the node. If RBG replaces the Pod and reschedules it elsewhere, weights on a host path, page cache, and compiled artifacts can become unreachable, and the engine must prepare them again. In-place update keeps the Pod on its node and restarts the container instead of replacing the whole Pod.

Kubernetes still pulls the new image according to the image reference and pull policy. If the node doesn't have the image, Kubernetes downloads it. Use [pre-deployment warmup](./warmup.md) to reduce image download time. In-place updates also affect service continuity: the same Pod restarts its container, and neither the engine process nor the GPU-resident cache is guaranteed to survive.

With one replica and zero surge, there is no serving redundancy. A container restart interrupts service even when the Pod UID is retained. To maintain traffic during the update, first add a healthy second replica (eight GPUs total and a PVC supporting concurrent mounts) and confirm that one replica can carry the load.

Apply this strategy to the existing role, retaining its complete pattern and template:

```yaml
name: inference
replicas: 1
annotations:
  rbg.workloads.x-k8s.io/role-inplace-scheduling: Preferred
  rbg.workloads.x-k8s.io/role-inplace-scheduling-granularity: Pod
rolloutStrategy:
  type: RollingUpdate
  rollingUpdate:
    type: InPlaceIfPossible
    maxUnavailable: 1
    maxSurge: 0
    inPlaceUpdateStrategy:
      gracePeriodSeconds: 30
```

Save the old image before changing anything. Then apply only the role-level strategy settings so that rollout behavior is in place before you submit the image revision. These JSON Patch operations assume the preceding chapter's single role; `test` rejects a different role:

```bash
export BASE_IMAGE="$(kubectl get rbg single-engine -o jsonpath='{.spec.roles[0].standalonePattern.template.spec.containers[0].image}')"
kubectl get pods -l rbg.workloads.x-k8s.io/group-name=single-engine -o json > single-before-update.json
kubectl patch rbg single-engine --type=json -p='[
  {"op":"test","path":"/spec/roles/0/name","value":"inference"},
  {"op":"add","path":"/spec/roles/0/annotations","value":{"rbg.workloads.x-k8s.io/role-inplace-scheduling":"Preferred","rbg.workloads.x-k8s.io/role-inplace-scheduling-granularity":"Pod"}},
  {"op":"add","path":"/spec/roles/0/rolloutStrategy","value":{"type":"RollingUpdate","rollingUpdate":{"type":"InPlaceIfPossible","maxUnavailable":1,"maxSurge":0,"inPlaceUpdateStrategy":{"gracePeriodSeconds":30}}}}
]'
```

The base manifest has no role annotations. If yours already has annotations, preserve them in the patch rather than replacing the whole map. Also note that adding the strategy can itself create a configuration revision; let that revision settle before submitting the image change.

<BestPracticeDiagram kind="inplace" />

Figure: U1/U2 are different Pod UIDs; v1/v2 are image versions. The first path preserves Pod identity but restarts containers. The second changes Pod identity and can reuse the old node's files when placement succeeds; neither path guarantees process or GPU cache retention.

## Update path and capacity budget

- `InPlaceIfPossible` retains the Pod for supported image changes and restarts containers; unsupported changes fall back to replacement.
- Plan for replacement when changing arguments, environment variables, volumes, ports, resources, or container membership.
- `RecreatePod` explicitly chooses replacement. Do not use deprecated `InPlaceOnly`.
- `maxUnavailable: 1` limits unavailable instances; count the capacity of a whole multi-Pod instance.
- `maxSurge: 0` avoids extra instances. Positive surge requires spare devices and memory and backend support.

Before an in-place update, the controller uses a Readiness Gate to stop normal ready-endpoint routing, waits `gracePeriodSeconds`, and then changes the image. Thirty seconds is illustrative; choose it from request duration, Router behavior, and retry policy. Do not treat the timer as proof of application-level draining. It does not replace deletion-time `terminationGracePeriodSeconds` or [lifecycle hooks](./runtime-hooks.md).

## Placement trade-offs

| Setting | Behavior |
| --- | --- |
| `Preferred` | Prefer historical nodes, allow alternatives for resource shortage or failure |
| `Required` | Require historical nodes; Pods can remain Pending when those nodes are unavailable |
| `Pod` granularity | Stable members return to their own historical nodes, useful for per-member shards |
| `Component` granularity | Interchangeable members use a component's historical node set |

Placement settings improve the chance of reuse; they do not create it. Weights, page cache, and persisted compilation files help only if they still exist at matching paths and with compatible versions. Process-local KV cache, GPU-resident cache, and GPU contexts are not guaranteed to survive a container restart, and shared-cache reuse requires engine support.

## Change the image and observe the restart

Use a tested immutable tag or digest for the new image; do not substitute an unrelated example image. `jq` generates the JSON-safe patch from the shell variable:

```bash
export NEW_IMAGE='YOUR_TESTED_SGLANG_GPU_IMAGE'
kubectl get pods -l rbg.workloads.x-k8s.io/group-name=single-engine -o json > single-before-update.json
kubectl patch rbg single-engine --type=json -p="$(jq -nc --arg image "$NEW_IMAGE" '[
  {op:"test",path:"/spec/roles/0/name",value:"inference"},
  {op:"replace",path:"/spec/roles/0/standalonePattern/template/spec/containers/0/image",value:$image}
]')"
kubectl get pods -l rbg.workloads.x-k8s.io/group-name=single-engine -w
```

Observe both the new image and a completed container restart before stopping the watch. A Ready condition printed immediately after submission can still describe the old container, so use the following checks instead of stopping at the first green status:

```bash
kubectl wait --for=condition=Ready pod/single-engine-inference-0 --timeout=30m
kubectl get pods -l rbg.workloads.x-k8s.io/group-name=single-engine -o json > single-after-update.json
jq -r '.items[] | [.metadata.name,.metadata.uid,.spec.nodeName,.spec.containers[0].image,.status.containerStatuses[0].imageID,.status.containerStatuses[0].restartCount] | @tsv' single-before-update.json single-after-update.json
kubectl get roleinstance single-engine-inference-0 -o yaml
kubectl logs single-engine-inference-0 -c engine --tail=200
```

For a supported image-only update, the expected result is an unchanged Pod UID and node, with a new container image ID and a restart count increase. Restart port-forward if needed and repeat [the 8999 health and chat requests](./standalone.md). Check errors, answer quality, model startup time, and time to first token (TTFT). UID retention by itself proves neither readiness nor cache reuse.

## Revert a failed image update

Do not continue to the canary exercise with a failing baseline. Restore the image saved before the experiment:

```bash
kubectl patch rbg single-engine --type=json -p="$(jq -nc --arg image "$BASE_IMAGE" '[
  {op:"test",path:"/spec/roles/0/name",value:"inference"},
  {op:"replace",path:"/spec/roles/0/standalonePattern/template/spec/containers/0/image",value:$image}
]')"
```

Confirm that the old image restarts and becomes Ready, then repeat the same requests. If rollback is blocked, use [pause and rollback](./rollback.md). Once the update is accepted, write the image and strategy back into `single-engine.yaml`, or a later apply may revert the exercise. The next chapters reuse this healthy workload without changing its model or four-GPU topology.

For more information, see [in-place update and scheduling practice](https://github.com/sgl-project/rbg/blob/main/doc/best-practice/en/04-configuring-inplace-update-and-scheduling-policies.md) and [update strategies](/docs/features/update-strategy).
