# What to do so every step fails

Every step in [demo.md](demo.md) is run as an admin (with your own Capsule kubeconfig). So each control below has to apply to admins too. **Don't exclude the admin group** from these policies, or the "after" run proves nothing.

Everything below was checked on mlc1 on 2026-12-16.

## Step 1 (home pod by name and IP) and step 5 (claim on a home volume)

- **Policy:** Kyverno ClusterPolicy `restrict-home-nfs`, in `cisl-cloud-charts` at `kustomizeInfra/kyvernoPolicies/base/ood-home-nfs-policy.yaml`.
- **Change:** set `failureAction: Enforce` in both rules (`restrict-home-nfs-pod` and `restrict-home-nfs-pvc`). Nothing else is needed: the rule matches the NFS path, not the server, so the IP versions are caught too.
- **Before enforcing:** `kubectl get policyreport -A | grep restrict-home-nfs` should show no real workloads that would be refused.
- **Verify:** `kubectl get clusterpolicy restrict-home-nfs -o jsonpath='{.spec.rules[*].validate.failureAction}'` prints `Enforce Enforce`.

## Step 2 (create an `ood-*` namespace)

- **Policy:** a new Kyverno ClusterPolicy that refuses creating any Namespace named `ood-*` unless the request comes from the identity OnDemand uses to create them. That's most likely the `ondemand` service account; confirm the name and namespace from `restrict-ondemand-scope`.
- **Why Kyverno and not only Capsule:** Capsule's `protectedNamespaceRegex: "^ood-"` stops tenant owners, but it may not apply to you as an admin. Kyverno applies to everyone, so it makes this step testable. Setting the Capsule option as well does no harm.
- **Verify:** after enforcing, a user who has never used OnDemand launches a session for the first time. Their `ood-<user>` namespace must still be created.

## Step 3 (privileged root pod)

- **Policy:** already deployed. The `kyverno-policies` Helm chart's baseline Pod Security set is on mlc1 as `ValidatingPolicy` objects (`disallow-privileged-containers`, `disallow-capabilities`, `disallow-host-path`, `disallow-host-namespaces`, and so on). All of them are `validationActions: [Audit]`.
- **Change:** set the chart's failure action to enforce, so `validationActions` becomes `[Deny]`. Add PolicyExceptions for system workloads that need privileges (Cilium, Ceph CSI and others).
- **Before enforcing:** `kubectl get policyreport -A` filtered for these policies shows what needs an exception.
- **Verify:** `kubectl get validatingpolicy -o custom-columns=NAME:.metadata.name,ACTIONS:.spec.validationActions` shows `[Deny]` for all of them.

## Step 4 (mount inside an ordinary pod)

- **Nothing to do.** Containers don't get mount rights by default, and step 3's `disallow-capabilities` stops anyone adding them.

## Step 6 (own NFS client): do this first

**Open today (2026-12-16):** from an ordinary pod in a tenant namespace, `nfs-ls` over NFSv4 claiming UID 41188 listed `/gpfs/u/home/ncote`. NFSv3 was refused. Any pod on mlc1 can claim any UID this way and read that user's home, so none of the admission policies help. Report it to the HPC team too: the v4 export should be at least as strict as v3, and `sec=krb5` would remove the problem at the source.

- **Policy:** one `CiliumClusterwideNetworkPolicy` that only blocks pods from speaking NFS to the GLADE servers:
  - `endpointSelector`: every pod outside the system namespaces, `ood-*` included.
  - `egressDeny`: `toCIDR` the GLADE NFS server IPs, and `toPorts` **2049** (NFS, TCP and UDP) and **111** (portmapper, TCP and UDP). Add the mountd port if the HPC team has pinned one. NFSv3 mount requests go to mountd, which otherwise picks a port at random.
  - `enableDefaultDeny: {egress: false, ingress: false}`. **This is the setting that matters most.** Without it, Cilium treats any pod a policy selects as "deny everything not allowed", and every selected pod would lose all other traffic. Check that mlc1's Cilium version supports it (1.15 or later).
- **Why this doesn't touch mounts:**
  - NFS volumes, including OnDemand's home, campaign and work mounts and `rda`'s mounts, are mounted by the **node's kernel** on the host network. A policy that selects pods never sees that traffic. Host Firewall is off on mlc1.
  - Pods keep all their other traffic, including to the same servers on other ports.
- **One way around it, closed by step 3:** a `hostNetwork: true` pod sends from the node, so this policy doesn't see it. `disallow-host-namespaces` in Enforce refuses those pods.
- **Why Cilium and not a plain NetworkPolicy:** it's cluster-scoped, so tenant owners can't delete it. Also, deny rules win over allow rules, whereas plain NetworkPolicies only add allowances: an owner's own "allow all egress" policy would cancel a NetworkPolicy, but not this.
- **IPs:** get the full list of GLADE NFS server addresses from the HPC team. Today that's at least `gladenfs.hpc.ucar.edu` (128.117.210.105 and .106) and `gladedm1.ucar.edu` (128.117.210.204), but DNS may not return every server.
- **Verify:**
  1. Run step 6 in a tenant namespace and in `ood-ncote`. Every `nfs-ls` must time out.
  2. In the same pod, `kubectl exec ... -- apt-get update` still works, which shows other traffic is unaffected.
  3. Launch an OnDemand session and open your home and campaign.
  4. Check that an existing GLADE-mounting workload (for example `rda`) still reads its data.

## Already in place (no change)

- Kyverno's validating webhooks use `failurePolicy: Fail`, so if Kyverno is down, nothing is admitted.
- mlc1 has no NFS CSI driver, so volumes can't reach GLADE another way.
- Ordinary users can't create PersistentVolumes (RBAC). Confirm once with `kubectl auth can-i create persistentvolumes --as=<any non-admin user>`.

## Rollout order

1. Run the demo and save the output (**before**).
2. Steps 1 and 5, then step 3: read the policy reports, add exceptions, enforce.
3. Step 2: add the namespace policy, then test a first-time OnDemand launch.
4. Step 6: add the Cilium policy, then test a session launch and a campaign mount.
5. Run the demo and save the output (**after**). Every step should show its "After" result.
