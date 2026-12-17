---
name: kubernetes
description: Use for any task that involves Kubernetes, kubectl, a cluster, or manifest files, before you change anything. Covers inspecting, changing, moving, deleting and verifying resources safely.
---
# Working with Kubernetes

The cluster is what runs. The manifests are what someone once applied. They can
differ, because people patch, scale and edit resources directly.

## 1. Look before you change

- `kubectl get all` is not all. It leaves out ConfigMaps, Secrets, PVCs,
  Ingresses, ServiceAccounts, Roles, NetworkPolicies, CronJob settings and custom
  resources. List what exists:
  `kubectl api-resources --verbs=list --namespaced -o name | xargs -n1 kubectl get -n <ns> --ignore-not-found --show-kind`
- A list only shows that something exists. Read the values with
  `kubectl get <kind> <name> -n <ns> -o yaml`.
- Before you edit the manifests, run `kubectl diff -f <dir>`. Exit code 1 means
  there are differences, not that it failed.
- For each difference, decide which side is right. If the task wants the current
  behaviour kept, the live value is right: put it in the manifests.
- Look for resources that are in the cluster but in no manifest. Applying the
  manifests somewhere else does not bring those along.

## 2. Change

- Make changes in the manifests and apply them, so the next deploy does not undo
  them. If you must patch the cluster, put the same change in the manifests.
- Do not write secret values in manifests or in your answer. Copy a Secret with
  `kubectl get ... -o json`, a filter and `kubectl apply -f -` in one pipe.
- Pods read environment variables only when they start. After a change to a
  ConfigMap or Secret, run `kubectl rollout restart`.
- Some fields cannot be changed, such as a Deployment's selector, or most of a
  PVC. Those need a new object.
- Names, labels, selectors, ports and references between resources have to keep
  matching. So do references to a namespace, also inside DNS names and
  RoleBindings.

## 3. Storage

- Deleting a PVC can delete its data. Check the reclaim policy with
  `kubectl get pv`. With `Delete`, set the volume to `Retain` first.
- A PVC belongs to one namespace, a PV to none. A new PVC normally gets a new,
  empty volume. To reuse a volume, clear the old `claimRef` once the old PVC is
  gone, and set `volumeName` in the new PVC.

## 4. Delete

- Delete last, after you have compared the new resources with the old ones, value
  by value. A deleted namespace takes everything in it along.
- Stop what uses a resource before you delete it. A PVC waits until no pod uses
  it, so the command hangs. Use `--timeout=60s` on deletes.

## 5. Verify

- `kubectl rollout status deploy/<name> -n <ns> --timeout=60s`
- Running is not the same as right. Read the live values again with `-o yaml`.
- A Service without endpoints reaches nothing: `kubectl get endpointslices -n <ns>`.
- PVCs are `Bound`, to the volume you expect.
- Apply the manifests once more. Everything should say `unchanged`.
