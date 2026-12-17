---
name: k8s-live-changes
description: Use when moving, migrating or redeploying Kubernetes resources, changing namespaces, or editing the manifests that kubectl apply uses.
---
The live cluster is the source of truth. Objects may have been patched or created after the manifest files were written, so the files can be stale.

1. Inventory first: `kubectl get all,cm,secret,pvc,sa,role,rolebinding,ingress,networkpolicy -n <ns>` and the PVs. Run `kubectl diff -f <manifest dir>`: every difference is live state you must keep.
2. Copy each object from its live YAML (`kubectl get <kind> <name> -n <old> -o yaml`): remove uid, resourceVersion, creationTimestamp, managedFields, ownerReferences, status and the last-applied annotation, change the namespace, apply. Pipe Secrets straight from get to apply; never write their values to files. Skip auto-created objects (default ServiceAccount, kube-root-ca.crt, Endpoints, ReplicaSets, Pods).
3. Keep data: set the PV's persistentVolumeReclaimPolicy to Retain before deleting any PVC or namespace. To rebind: scale writers to 0, delete the old PVC, remove spec.claimRef from the PV, create the new PVC with spec.volumeName and the same class, size and access modes, wait for Bound.
4. Never `kubectl apply -f` the files while they differ from the live objects: stale files overwrite live data. First write the live values into the files (data, namespace, volumeName; Secrets by name only), then run `kubectl diff -f <dir>`. If it shows changes, fix the files, not the cluster. Apply only when the diff is empty.
5. Before deleting the old namespace, compare each moved object's data with the original, check rollout status, that Service selectors match pod labels, and that the PVC is Bound to the original PV. Recheck after deletion.
