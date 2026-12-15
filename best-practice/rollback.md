---
title: "Release pause and rollback"
---

## Introduction

Continue from [canary image release](./canary-update.md): `single-engine` has Stateful identities `[0,1,2]`, each using four GPUs and TP4. The canary changes only the image; model paths, PVC, port 8999, and runtime and lifecycle settings remain unchanged. Assume instance 2 fails the request comparison. Use the same test namespace, `kubectl`, `jq`, and the saved `single-before-canary.json`. Don't deploy a broken image for this exercise.

The first action is to stop the release, not to repair it. Pause before lowering the partition further so that no additional instance receives the faulty image while you investigate. The following role-level configuration describes the resulting state. The command changes only `paused`, preserving the current partition and budgets:

```yaml
rolloutStrategy:
  type: RollingUpdate
  rollingUpdate:
    type: InPlaceIfPossible
    paused: true
    partition: 2
    maxUnavailable: 1
```

```bash
kubectl patch rbg single-engine --type=json -p='[
  {"op":"test","path":"/spec/roles/0/name","value":"inference"},
  {"op":"add","path":"/spec/roles/0/rolloutStrategy/rollingUpdate/paused","value":true}
]'
kubectl get rbg single-engine -o json > single-failed-canary.json
kubectl get roleinstance -l rbg.workloads.x-k8s.io/group-name=single-engine -o yaml
kubectl get events --sort-by=.lastTimestamp
kubectl logs single-engine-inference-2 -c engine --tail=200 > single-canary-failed.log
```

Pause stops subsequent rollout. It does not stop running requests, and it does not revert the canary that already runs the new image. Stop test load; in production, remove the faulty instance through the configured traffic controller and check remaining capacity. Because normal Service routing includes ready canary Pods, pausing alone does not isolate traffic.

## Restore the saved image without a plugin

Before writing the rollback, compare the saved and failed configurations and verify that the previous image is still pullable and compatible with the unchanged weights. This exercise restores only the image and releases pause and partition together; replicas, exclusions, and runtime references remain intact:

```bash
jq '.spec.roles[0] | {name,replicas,annotations,rolloutStrategy,image:.standalonePattern.template.spec.containers[0].image}' single-before-canary.json single-failed-canary.json
export BASE_IMAGE="$(jq -er '.spec.roles[] | select(.name == "inference") | .standalonePattern.template.spec.containers[] | select(.name == "engine") | .image | select(type == "string" and length > 0)' single-before-canary.json)"
: "${BASE_IMAGE:?Old image not found; check the pre-canary snapshot}"
kubectl patch rbg single-engine --type=json -p="$(jq -nc --arg image "$BASE_IMAGE" '[
  {op:"test",path:"/spec/roles/0/name",value:"inference"},
  {op:"replace",path:"/spec/roles/0/standalonePattern/template/spec/containers/0/image",value:$image},
  {op:"add",path:"/spec/roles/0/rolloutStrategy/rollingUpdate/paused",value:false},
  {op:"add",path:"/spec/roles/0/rolloutStrategy/rollingUpdate/partition",value:0}
]')"
```

Check the extracted image value before running the patch. If the saved file is absent or extraction fails, recover the value from the reviewed source manifest rather than applying the exported API object wholesale. For a canary that changed more than the image, restore every changed template field, or use a reviewed historical revision.

## Optional: restore a retained ControllerRevision

RBG retains historical templates in `ControllerRevision`. This alternative is useful when more than the image changed, but it requires the custom `kubectl rbg` plugin matching the server release. Check `kubectl rbg rollout --help` and follow [revision operations](/docs/features/revision); native `kubectl rollout undo` is not the RBG command. Use the actual workload namespace and select a retained, previously validated revision:

```bash
export NS="$(kubectl config view --minify -o jsonpath='{.contexts[0].context.namespace}')"
export NS="${NS:-default}"
kubectl rbg rollout history single-engine -n "$NS"
export REVISION=2
kubectl rbg rollout diff single-engine -n "$NS" --revision="$REVISION"
kubectl rbg rollout undo single-engine -n "$NS" --revision="$REVISION"
```

Replace `2` with the revision chosen from history. `history` and `diff` are read-only; `undo` writes configuration and is still subject to rollout constraints. Choose one restoration method. History retention is finite, so keep reviewed source manifests and pre-release snapshots.

## Recheck rollback scope

Read the restored RBG after the write. Historical `paused`, `partition`, and rollout settings govern further progress, so a restored template can still refuse to roll out. For a complete rollback, set the target roles to `paused: false` and `partition: 0`, then check unavailability budgets and cross-role constraints.

Verify that template rollback preserves current replica counts, selective-retirement input, and committed member identities. Keep the boundary in mind: an independent `CoordinatedPolicy`, ConfigMaps, Secrets, Profiles, Router settings, and model files are not part of the same snapshot. Verify them separately, including old-image availability, model paths, and cross-role protocol compatibility.

## Validate service recovery

```bash
kubectl get rbg single-engine -o yaml
kubectl get roleinstance -l rbg.workloads.x-k8s.io/group-name=single-engine -o yaml
kubectl get pods -l rbg.workloads.x-k8s.io/group-name=single-engine -o custom-columns='NAME:.metadata.name,UID:.metadata.uid,IMAGE:.spec.containers[*].image'
kubectl get roleinstanceset single-engine-inference -o yaml
```

Wait for the old image to reach every eligible instance and for the canary container to restart; an immediate Ready condition can still describe the failed container. Verify that instances `[0,1,2]` remain and that `replicas: 3` stays unchanged. Repeat the preceding chapter's direct instance-2 request on local port 19002, then the Service request on 8999, and compare the same answers, errors, and latency. A successful patch or `undo` is only a configuration write; it does not prove recovered inference.

If progress stops, inspect pause, partition, unavailable budgets, unreleased lifecycle labels, image-pull and model-loading errors, and GPU and node-memory availability. This standalone exercise has no CoordinatedPolicy; when applying the procedure to PD, also check the independent policy and cross-role protocol compatibility. Do not delete all Pods to bypass the cause.

After service recovery, write the accepted image and rollout settings into `single-engine.yaml`, keeping the current replicas and exclusions. Resume traffic only after the same acceptance checks pass. Finish the previous chapter's scale-down cleanup separately; rollback does not undo selective retirement or restore dense ordinals.

For more information, see [revision history](/docs/features/revision), [rolling update practice](https://github.com/sgl-project/rbg/blob/main/doc/best-practice/en/03-configuring-rolling-updates.md), and [canary image release](./canary-update.md).
