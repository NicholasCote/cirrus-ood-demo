# Summary: CIRRUS Open OnDemand home-directory security (2026-12-16)

**Goal:** only Open OnDemand can mount a user's home on CIRRUS (mlc1). A user with `kubectl` access can't mount anyone's home, or read it as someone else, whether by mistake, on purpose, or through an AI agent acting for them. Admins are trusted and out of scope.

**How it's proven:** the six steps in [docs/demo.md](docs/demo.md), using the files in [manifests/](manifests/), are run as `ncote` with the Capsule kubeconfig, once before enforcement and once after. When every step shows its "After" result, this is done. Details for each policy are in [docs/requirements.md](docs/requirements.md).

## Policies to implement and enforce (in this order)

1. **Block pods from speaking NFS to GLADE (step 6). Urgent.**
   - **Why:** a plain pod running its own NFS client over NFSv4 read `/gpfs/u/home/ncote`, using a UID it simply claimed (tested 2026-12-16). Any pod on mlc1 can do this for any user. No admission policy can see it.
   - **What:** a new `CiliumClusterwideNetworkPolicy`:
     - selects pods in all non-system namespaces, `ood-*` included;
     - `egressDeny` to the GLADE NFS server IPs on ports 2049 and 111 (and the mountd port, if the HPC team pins one);
     - `enableDefaultDeny: {egress: false, ingress: false}`, so nothing else is blocked. This needs Cilium 1.15 or later.
   - **Not affected:** node-mounted NFS volumes (OnDemand, campaign, `rda`).

2. **Home-directory policy to Enforce (steps 1 and 5).**
   - **What:** existing Kyverno ClusterPolicy `restrict-home-nfs` (`kustomizeInfra/kyvernoPolicies/base/ood-home-nfs-policy.yaml`). Set `failureAction: Enforce` on both rules, the pod rule and the claim rule.
   - **First:** check `kubectl get policyreport -A | grep restrict-home-nfs` for real workloads it would refuse.

3. **Pod Security baseline to Deny (step 3, and it backs up step 6).**
   - **What:** the existing `kyverno-policies` chart's `ValidatingPolicy` set: `disallow-privileged-containers`, `disallow-capabilities`, `disallow-host-path`, `disallow-host-namespaces` and the rest. Change them from `[Audit]` to `[Deny]`.
   - **First:** add PolicyExceptions for system workloads, using the policy reports.

4. **Reserve `ood-*` namespaces (step 2).**
   - **What:** a new Kyverno ClusterPolicy that refuses creating a Namespace named `ood-*` unless the request comes from OnDemand's own identity (probably the `ondemand` service account). Optionally also set Capsule `protectedNamespaceRegex: "^ood-"`.
   - **Then:** check that a first-time OnDemand user's launch still creates their namespace.

**No change needed:**
- Step 4: an ordinary pod can't mount anything.
- Ordinary users can't create PersistentVolumes.
- Kyverno fails closed (`failurePolicy: Fail`).
- There's no NFS CSI driver on mlc1.

**Rule for all four:** don't exclude the admin group. The demo runs as an admin, so an exclusion would make the "after" run meaningless.

## For the HPC team

- The home export accepts **NFSv4** from mlc1 with a client-chosen UID, while NFSv3 mount requests are refused. Ask them to make v4 at least as strict as v3, and to check the server logs from the 2026-12-16 test to see why the two differ.
- Ask for the full list of GLADE NFS server IPs for policy 1.
- Longer term: `sec=krb5` would make a claimed UID meaningless.
- Out of scope for CIRRUS: home-directory permissions, such as world-readable credentials.

## Next

1. Policy 1 first, then rerun step 6: `nfs-ls` must time out, and `apt-get update` in the same pod must still work.
2. Policies 2–4, each in Audit, then exceptions, then Enforce.
3. Run the full demo again and save the output as the "after".
