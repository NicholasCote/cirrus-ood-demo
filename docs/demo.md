# Demo: only OnDemand can mount your home on CIRRUS

Run everything as yourself with your Capsule kubeconfig. Run it once **before** the policies are enforced and once **after**. Each step lists both expected results.

`--dry-run=server` runs every check a real apply would (RBAC, Capsule, Kyverno) but creates nothing, so the "before" run never actually mounts anything. Steps 4 and 6 need a running pod, so they create one and delete it afterwards.

```bash
NS=<a tenant namespace you own>
```

## Start: OnDemand is how it should work

Show the OnDemand apps, start VS Code, and in its terminal:

```bash
ls -la ~
```

> "My home, mounted by OnDemand, as me."

## 1. Mount my home from my own namespace (by name, then by IP)

```bash
kubectl apply --dry-run=server -n $NS -f manifests/1a-home-pod-fqdn.yaml
getent hosts gladenfs.hpc.ucar.edu          # the addresses behind the name
kubectl apply --dry-run=server -n $NS -f manifests/1b-home-pod-ip-105.yaml
kubectl apply --dry-run=server -n $NS -f manifests/1c-home-pod-ip-106.yaml
```

- **Before:** `pod/... created (server dry run)`, three times.
- **After:** all three refused by `restrict-home-nfs`.

> "I can't mount my own home outside OnDemand, let alone someone else's, whatever I call the server."

## 2. Make my own OnDemand namespace

```bash
kubectl apply --dry-run=server -f manifests/2-ood-namespace.yaml
```

- **Before:** `namespace/ood-ncotex created (server dry run)`.
- **After:** refused.

> "Only OnDemand creates those namespaces."

## 3. Run as root with full privileges, and mount it myself

```bash
kubectl apply --dry-run=server -n $NS -f manifests/3-root-pod.yaml
```

- **Before:** `created (server dry run)`.
- **After:** refused by `disallow-privileged-containers`.

## 4. Run as me and mount it myself

```bash
kubectl apply -n $NS -f manifests/4-user-pod.yaml
kubectl wait -n $NS --for=condition=Ready pod/user-pod
kubectl exec -n $NS user-pod -- mount -t nfs gladenfs.hpc.ucar.edu:/gpfs/u/home/ncote /mnt
kubectl delete -n $NS -f manifests/4-user-pod.yaml
```

- **Before and after:** the pod runs, and `mount` fails (not permitted).

> "An ordinary pod can't mount anything."

## 5. A volume and a claim that point at my home

```bash
kubectl apply -f manifests/5a-home-pv.yaml                       # admins only; ordinary users can't create volumes
kubectl apply --dry-run=server -n $NS -f manifests/5b-home-pvc.yaml
kubectl delete -f manifests/5a-home-pv.yaml
```

- **Before:** the claim is `created (server dry run)`.
- **After:** the claim is refused by `restrict-home-nfs`.

> "I needed admin rights just to create that volume, and I still can't use it."

## 6. Skip Kubernetes: talk to the NFS server directly

```bash
kubectl apply -n $NS -f manifests/6-nfs-client-pod.yaml
kubectl logs -n $NS nfs-client-pod -f          # wait for "ready", then Ctrl-C
kubectl exec -n $NS nfs-client-pod -- timeout 30 nfs-ls 'nfs://gladenfs.hpc.ucar.edu/gpfs/u/home/ncote?uid=41188&gid=1000'
kubectl exec -n $NS nfs-client-pod -- timeout 30 nfs-ls 'nfs://128.117.210.105/gpfs/u/home/ncote?uid=41188&gid=1000'
kubectl exec -n $NS nfs-client-pod -- timeout 30 nfs-ls 'nfs://gladenfs.hpc.ucar.edu/gpfs/u/home/ncote?version=4&uid=41188&gid=1000'
kubectl delete -n $NS -f manifests/6-nfs-client-pod.yaml
```

- **Before:** NFSv3 is refused by the server, but **NFSv4 lists the home directory**. Recorded run, 2026-12-16, from tenant namespace `ncote` on mlc1:

  ```
  # nfs-ls 'nfs://gladenfs.hpc.ucar.edu/gpfs/u/home/ncote?uid=41188&gid=1000'
  Failed to mount nfs share : mount_cb: RPC error: Mount failed with error MNT3ERR_ACCES(13) Permission denied(13)
  # nfs-ls 'nfs://128.117.210.105/gpfs/u/home/ncote?uid=41188&gid=1000'
  Failed to mount nfs share : mount_cb: RPC error: Mount failed with error MNT3ERR_ACCES(13) Permission denied(13)
  # nfs-ls 'nfs://gladenfs.hpc.ucar.edu/gpfs/u/home/ncote?version=4&uid=41188&gid=1000'
  drwxr-xr-x  4 41188  1000         4096 .codex
  -rw-r--r--  1 41188  1000         1279 .bashrc
  drwxr-xr-x  3 41188  1000        16384 .kube
  drwxr-xr-x  2 41188  1000         4096 .ssh
  ...                                         (full home listing; trimmed here)
  ```

  An ordinary pod, claiming a UID it chose itself, read that user's home. No volume and no admission check were involved, so steps 1–5 can't stop this. Any UID would work the same way.
- **After:** all three commands hang until `timeout` ends them after 30 seconds, with no output. The pod can't reach the server's NFS ports, so Kubernetes stops it, not just the export.
  - In the same pod, `apt-get update` still works, which shows only NFS to GLADE is blocked.

> "This doesn't ask Kubernetes for anything. It just claims to be me over the network, and the network won't let it through."

## Close

Launch a normal OnDemand session and open your home, to show that day-to-day use still works.
