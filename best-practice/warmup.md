---
title: "Pre-deployment warmup"
---

import BestPracticeDiagram from '@site/src/components/BestPracticeDiagram';

## Introduction

When model weights live on remote storage, each scheduled instance can repeat the same expensive storage reads before it can serve. `RoleBasedGroupWarmup` moves that preparation ahead of deployment by running a one-time node preparation task, including image preload and custom containers.

Warmup prepares files, but the engine still loads the model into GPU memory and initializes distributed communication. Warmup moves storage reads earlier; it doesn't eliminate model startup.

Choose the target before copying anything. Use `targetNodes` before deployment, or `targetRoleBasedGroup` to discover nodes from an existing RBG's scheduled members. These targets are mutually exclusive, as are `targetNodes.nodeNames` and `nodeSelector`. Align prepared nodes with workload placement. If the scheduler can place instances onto nodes that weren't warmed, those instances still read remote storage.

## Copy into a versioned local path

This is a complete Warmup resource structure. Replace the node names and create a `models-source` PVC (PersistentVolumeClaim) in the same namespace. It assumes source files under `model-v1/` and a storage driver that supports concurrent reads from the selected nodes. Check local capacity and write permissions beforehand; do not copy untrusted files into arbitrary host paths.

```yaml
apiVersion: workloads.x-k8s.io/v1alpha2
kind: RoleBasedGroupWarmup
metadata:
  name: model-v1-warmup
spec:
  policies:
    parallelism: 2
    backoffLimitPerNode: 1
    maxFailedNodes: 0
    globalTimeoutSeconds: 14400
  targetNodes:
    nodeNames: [node-a, node-b]
    imagePreload:
      images: [lmsysorg/sglang:v0.5.9]
    customizedAction:
      completionPolicy: AllSucceeded
      containers:
        - name: copy-model
          image: busybox:1.36
          command: [sh, -c]
          args:
            - |
              set -eu
              test -d /source/model-v1
              mkdir -p /local/model-v1
              cp -a /source/model-v1/. /local/model-v1/
              sync
          resources:
            requests: {cpu: "1", memory: "256Mi"}
            limits: {memory: "1Gi"}
          volumeMounts:
            - {name: source, mountPath: /source, readOnly: true}
            - {name: local, mountPath: /local}
      volumes:
        - name: source
          persistentVolumeClaim: {claimName: models-source}
        - name: local
          hostPath: {path: /var/lib/rbg-models, type: DirectoryOrCreate}
```

The directory name carries meaning. Pin `model-v1` to a specific model revision, and verify file sizes and checksums after copying; completing `cp` doesn't prove that the engine can read a complete model. The example script only copies and syncs; it doesn't implement integrity checks, resumable transfers, or atomic publication. Configure production scripts to handle retry residue and publish usable directories only after verification. Add suitable `spec.tolerations` for tainted target nodes.

The following excerpt shows the related engine Pod:

```yaml
containers:
  - name: engine
    args: [--model-path, /models/model-v1, --host, 0.0.0.0, --port, "8000"]
    volumeMounts:
      - {name: model-cache, mountPath: /models, readOnly: true}
volumes:
  - name: model-cache
    hostPath: {path: /var/lib/rbg-models, type: Directory}
```

This excerpt omits the image, command, device resources, and probes; supply complete engine arguments in the real manifest. The host path and version directory must match warmup, and placement must stay on nodes whose preparation succeeded. Otherwise, the engine starts with a missing or stale local path.

<BestPracticeDiagram kind="warmup" />

Figure: Preparation happens before engine startup. Each selected node needs its own verified copy; scheduling and paths must match. Warmup moves the storage read earlier but does not eliminate model loading or communication initialization. Page-cache reuse depends on cache retention and memory pressure.

## Set failure and time budgets

- `parallelism: 2` prepares two nodes concurrently; adjust for storage throughput and node I/O (input/output).
- `backoffLimitPerNode: 1` bounds retries and `maxFailedNodes: 0` tolerates no permanently failed nodes.
- Without `maxFailedNodes`, the overall job can report `Completed` even when some nodes failed. Check node-level results instead of trusting the aggregate phase.
- `globalTimeoutSeconds: 14400` is an illustrative four-hour budget measured from object creation, including target readiness waits. Size it for actual data volume and throughput.
- Configure pull Secrets for private images in the corresponding actions. Image preload and custom actions share a warmup Pod on each node; all custom containers must finish successfully.

## Validate before deploying

Apply the Warmup manifest and inspect the Warmup object and its Pods:

```bash
kubectl apply -f model-v1-warmup.yaml
kubectl get rolebasedgroupwarmup model-v1-warmup -o yaml
kubectl get pods -o wide
```

Check `status.desired`, `succeeded`, `failed`, `customizedActionResults`, and file integrity on each node. Inspect the logs of the actual generated warmup Pods, not only the Warmup object. After the engine starts, confirm placement and local reads, then compare cold and warmed startup times to measure the improvement.

Retain failure information for diagnosis. Optional `ttlSecondsAfterFinished` cleans up the Warmup and its owned Pods; host-cache capacity, version eviction, and permissions remain separate responsibilities.

For more information, see [Warmup API](/docs/reference/api), [placement and node caches](./inplace-update.md), and [upstream deployment practice](https://github.com/sgl-project/rbg/blob/main/doc/best-practice/en/01-deploy-inference-service.md).
