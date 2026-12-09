# Layer 4 — Admission: only verified images run (Kyverno)

**Repository:** [ste777V6/supply-chain](https://github.com/ste777V6/supply-chain)
**Cluster:** homelab kubeadm cluster on Proxmox (1 control plane + 3 workers)
**Policy:** `k8s/kyverno/ivpol-supply-chain.yaml`, an `ImageValidatingPolicy` named `supply-chain-verify`
**Status:** implemented and verified on 8 Dec 2026. Current mode: **`Deny`, `failurePolicy: Fail`, scoped to namespace `sc-test`.**

---

## 1. Purpose

Layer 3 produces a signed image digest with a signed SLSA provenance and a signed SPDX SBOM. Layer 4 makes the cluster **check all three at the moment a pod is created**, and refuse the pod if any check fails.

| Layer | Where | Output |
|---|---|---|
| 1. Commit | Laptop hooks | Clean commits |
| 2. Pull request | GitHub checks + rulesets | Mergeable code |
| 3. Build on `main` | GitHub Actions | Signed, attested image digest |
| **4. Admission** | **Kubernetes (Kyverno)** | **Only verified images run** |

A pod that uses `ghcr.io/ste777v6/supply-chain*` is admitted only if **all three** are true:

1. the image has a cosign signature whose keyless certificate was issued to `https://github.com/ste777V6/supply-chain/.github/workflows/L3-supply-chain.yml@refs/heads/main` by `https://token.actions.githubusercontent.com`, and the signature is in Rekor;
2. it has an in-toto attestation of type `https://slsa.dev/provenance/v1`, signed by the same identity;
3. it has an in-toto attestation of type `https://spdx.dev/Document/v2.3` (the SBOM), signed by the same identity.

```mermaid
flowchart LR
  A[kubectl / controller<br/>creates Pod] --> B[kube-apiserver]
  B -->|ValidatingWebhook<br/>ivpol.validate.kyverno.svc-fail-finegrained-supply-chain-verify<br/>only namespace sc-test| C[Kyverno admission controller]
  C -->|image refs matching<br/>ghcr.io/ste777v6/supply-chain*| D[(GHCR<br/>signature + attestations<br/>as OCI referrers)]
  C -->|tlog check| E[(Rekor<br/>rekor.sigstore.dev)]
  C -->|all 3 checks pass| F[Pod admitted]
  C -->|any check fails| G[Request denied<br/>with the policy message]
  H[Kyverno reports controller<br/>background scan] -.->|re-checks running pods| D
  H -.-> I[PolicyReport per pod]
```

---

## 2. Platform

### 2.1 Versions

| Component | Before this layer | Now |
|---|---|---|
| Kubernetes (all 4 nodes) | 1.28.15 | **1.35.11** |
| etcd | 3.5.15 | **3.6.6** |
| CoreDNS | 1.10.1 | **1.13.1** |
| Calico | 3.25.0 | **3.33.1** |
| containerd | 1.7.27 | 1.7.27 |
| Helm | — | **v4.3.0** (official apt repo, key fingerprint checked) |
| Kyverno | — | **v1.20.0** (Helm chart 3.10.0) |
| Node OS | Ubuntu 22.04.5 LTS | Ubuntu 22.04.5 LTS (root LV extended 15 → 30 GB) |

### 2.2 Why the cluster had to be upgraded first

Kyverno 1.20 supports Kubernetes 1.34–1.37, and `ImageValidatingPolicy` (`policies.kyverno.io/v1`) is the stable, current API (`ClusterPolicy` with `verifyImages` is deprecated). The cluster was on 1.28, which reached end of life on 2024-10-22. kubeadm cannot skip minor versions, so the upgrade went **1.28 → 1.29 → … → 1.35, one minor at a time**, with an etcd snapshot before every round and Calico upgraded in between (3.25 → 3.27.5 → 3.29.7 → 3.31.7 → 3.33.1) to stay inside each release's tested Kubernetes range.

Problems hit on the way, and what they taught:

| Round | Problem | Cause | Fix / rule adopted |
|---|---|---|---|
| 1.29 | `Version '1.29.15-*' not found` on worker-2 | The node's `kubernetes.list` still pointed to the v1.28 repo (pkgs.k8s.io has one repo per minor) | Update the repo line on **every** node before each round |
| 1.30 | `kubeadm upgrade plan` failed with a `CreateJob` timeout | The health-check Job has a 15 s deadline; the first image pull was slower | `kubeadm config images pull` first |
| 1.31 | **All restarted pods failed** with `CreateContainerConfigError: services have not yet been read at least once` | Kubelets were upgraded to 1.31 **before** `kubeadm upgrade apply`. The 1.31 kubelet lists Services with the `spec.clusterIP` field selector, which the 1.30 API server does not support (version-skew violation: a kubelet must never be newer than the API server) | etcd snapshot, then `kubeadm upgrade apply v1.31.14 --ignore-preflight-errors=CreateJob` (static pods are exempt from the check). Rule: **`kubectl version` must show the new server version before any kubelet is touched** |
| 1.33 | `conntrack` and `cri-tools` marked as auto-removable | Package dependency change | `apt-mark manual conntrack cri-tools`; never run `apt autoremove` on the nodes |
| 1.34 | etcd 3.5.24 → 3.6.5 | etcd requires every 3.5 member to be on **3.5.32 or later** before moving to 3.6 | Bumped the static-pod image to `etcd:3.5.36-0`, confirmed with `endpoint status`, then upgraded |
| 1.35 | All pods `Pending`: every node had the `disk-pressure` taint | 15 GB root disks filled with images, journals (up to 1.3 GB per node) and kubeadm etcd backups (~3.5 GB on master) | Pruned images, capped journald at 300 MB, extended the root LV to 30 GB on all nodes, removed old `kubeadm-backup-etcd-*` folders |

### 2.3 Kyverno installation

Installed with Helm from the official chart (`kyverno/kyverno` 3.10.0, appVersion v1.20.0), one replica per controller. The chart's default webhook configuration **excludes `kube-system` and `kyverno`**, so a broken policy cannot lock out the control plane or Kyverno itself.

---

## 3. The policy

```yaml
apiVersion: policies.kyverno.io/v1
kind: ImageValidatingPolicy
metadata:
  name: supply-chain-verify
spec:
  webhookConfiguration:
    timeoutSeconds: 30
  failurePolicy: Fail
  validationActions:
    - Deny
  matchConstraints:
    namespaceSelector:
      matchExpressions:
        - key: kubernetes.io/metadata.name
          operator: In
          values: ["sc-test"]
    resourceRules:
      - apiGroups: [""]
        apiVersions: ["v1"]
        operations: ["CREATE"]
        resources: ["pods"]
  matchImageReferences:
    - glob: ghcr.io/ste777v6/supply-chain*
  validationConfigurations:
    mutateDigest: false
    verifyDigest: false
    required: false
  attestors:
    - name: l3workflow
      cosign:
        keyless:
          identities:
            - issuer: https://token.actions.githubusercontent.com
              subject: https://github.com/ste777V6/supply-chain/.github/workflows/L3-supply-chain.yml@refs/heads/main
        ctlog:
          url: https://rekor.sigstore.dev
  attestations:
    - name: slsa
      intoto:
        type: https://slsa.dev/provenance/v1
    - name: sbom
      intoto:
        type: https://spdx.dev/Document/v2.3
  validations:
    - expression: >-
        images.containers.map(image, verifyImageSignatures(image, [attestors.l3workflow])).all(e, e > 0)
      message: image is not signed by L3-supply-chain.yml on main
    - expression: >-
        images.containers.map(image, verifyAttestationSignatures(image, attestations.slsa, [attestors.l3workflow])).all(e, e > 0)
      message: missing or invalid SLSA provenance attestation
    - expression: >-
        images.containers.map(image, verifyAttestationSignatures(image, attestations.sbom, [attestors.l3workflow])).all(e, e > 0)
      message: missing or invalid SPDX SBOM attestation
```

Design choices:

| Field | Value | Why |
|---|---|---|
| `kind` | `ImageValidatingPolicy` v1 | Stable API in Kyverno 1.20. The structure follows Kyverno's own v1.20.0 conformance test `cosign-attestation-extract-cache-hit`, **without** its `insecureIgnoreSCT` |
| `subject` | exact workflow path **and** `@refs/heads/main` | Only images built by L3 on `main` are trusted. A PR build, another branch or a renamed workflow does not match (proved by T2/D2) |
| `ctlog.url` | `https://rekor.sigstore.dev` | The repo is public, so L3 signs on Sigstore's public-good instance |
| `attestations` | SLSA provenance + SPDX SBOM | A signature alone proves who signed; the attestations prove how the image was built and what is in it |
| `matchConstraints.namespaceSelector` | `sc-test` only | Limits the blast radius while the policy is new (D4 proves other namespaces are untouched). Widen it after the open items in section 7 |
| `validationActions` | `Deny` | Enforce. Kept `Audit` until all Audit tests passed |
| `failurePolicy` | `Fail` | If Kyverno cannot be reached, pods in scope are refused (fail-closed). See section 5.4 for what this does **not** cover |
| `mutateDigest` / `verifyDigest` / `required` | `false` | Test images are already referenced by digest. Turning these on (pin tags to digests, require a digest, require every image to be checked) is an open item |

How `validationActions` and `failurePolicy` interact, from the v1.20.0 CRD description of `validationActions`:

> If a validation evaluates to false it is always enforced according to these actions. Failures defined by the … FailurePolicy are enforced according to these actions only if the FailurePolicy is set to Fail, otherwise the failures are ignored. This includes compilation errors, runtime errors and misconfigurations of the policy.

So a **FAIL** (wrong signer, no signature) is denied either way; an **error** (registry or DNS unreachable, webhook down) is denied only with `Fail`.

---

## 4. Test images

| Name | Image | What it is |
|---|---|---|
| T1 / D1 | `ghcr.io/ste777v6/supply-chain@sha256:a5e264c67111107f157753b11d92794a938a05db88def52d6885d66cf349901e` | L3-supply-chain run #3 (commit `f18604a`), signed by `L3-supply-chain.yml@refs/heads/main` |
| T2 / D2 | `ghcr.io/ste777v6/supply-chain@sha256:60e937acfafe377bda04331f6455a9e6f3a26a133ab965499505bd8703018d76` | First L3 run (commit `a109f59`), signed by the workflow's **old name** `supply-chain.yml` |
| T3 / D3 | `ghcr.io/ste777v6/supply-chain-unsigned@sha256:b7f3d86d6e84fc17718c48bcde1450807faa2d56704205c697b4bd5df7b9e29f` | `busybox:1.36` (linux/amd64) pushed by hand, **no signature**. Separate public package, so the real package stays clean; it still matches the glob |
| T4 | `busybox:1.36` (Docker Hub) | Outside the glob |

---

## 5. Evidence

### 5.1 Audit mode (8 Dec 2026)

Policy in `Audit`; results from the PolicyReports (background scan).

| Pod | Expected | PASS | FAIL | ERROR |
|---|---|---|---|---|
| `t1-signed` | pass | **1** | 0 | 0 |
| `t2-old-signer` | fail | 0 | **1** | 0 |
| `t3-unsigned` | fail | 0 | **1** | 0 |
| `t4-out-of-scope` | not checked | 1 | 0 | 0 |

T1 message: `success`. T2 message (excerpt):

```
image is not signed by L3-supply-chain.yml on main; ... attestor "l3workflow": failed to verify cosign signatures:
no matching attestations: failed to verify certificate identity: no matching CertificateIdentity found, last error:
expected SAN value "https://github.com/ste777V6/supply-chain/.github/workflows/L3-supply-chain.yml@refs/heads/main",
got "https://github.com/ste777V6/supply-chain/.github/workflows/supply-chain.yml@refs/heads/main"
```

The identity mismatch is listed three times because all three validations (signature, SLSA, SBOM) were signed by the old identity. This is the same identity pinning that caught the rename in Layer 3 (03-build-layer.md, section 4.6), now enforced by the cluster.

**T4 is a vacuous PASS, not "verified".** Checked in the Kyverno v1.20.0 source:

- the policy still matches the pod (`matchConstraints` covers every pod CREATE); `matchImageReferences` only **filters the image list**. Images that do not match are dropped, and the category list is left empty on purpose (`pkg/image/verification/evaluator/policy.go`, line 270: `ensure image.containers is always [] in CEL`); there is no "skip if no images" step afterwards;
- with an empty list, `.all(e, e > 0)` is `true` in CEL, so the result is PASS;
- `verifyImageSignatures` applies the same filter (`pkg/cel/libs/imageverify/impl.go`, line 177: `skipping image, no matchImageReferences match`).

Consequences: no security gap (T4 was never in scope), but **a PASS in a PolicyReport does not always mean "signed and verified"**; and in a pod with mixed images (our image plus a third-party sidecar) only our image is checked.

### 5.2 Deny mode (8 Dec 2026)

Policy in `Deny`, scoped to `sc-test`, `failurePolicy: Ignore` at the time.

| Test | Namespace | Expected | Result |
|---|---|---|---|
| D1 signed by L3 on `main` | sc-test | created | `pod/d1-signed created` ✅ |
| D2 old signer identity | sc-test | denied | **denied** ✅ |
| D3 unsigned | sc-test | denied | **denied** ✅ |
| D4 unsigned | sc-other | created (out of scope) | `pod/d4-unsigned-other-ns created` ✅ |

D2:
```
Error from server: admission webhook "ivpol.validate.kyverno.svc-ignore-finegrained-supply-chain-verify" denied the request:
Policy supply-chain-verify failed: image is not signed by L3-supply-chain.yml on main; ...
expected SAN value "https://github.com/ste777V6/supply-chain/.github/workflows/L3-supply-chain.yml@refs/heads/main",
got "https://github.com/ste777V6/supply-chain/.github/workflows/supply-chain.yml@refs/heads/main"
```

D3:
```
Error from server: admission webhook "ivpol.validate.kyverno.svc-ignore-finegrained-supply-chain-verify" denied the request:
Policy supply-chain-verify failed: image is not signed by L3-supply-chain.yml on main; verification details:
image "ghcr.io/ste777v6/supply-chain-unsigned@sha256:b7f3d86d...", attestor "l3workflow": failed to verify cosign signatures: no signatures found
```

The webhook name `…svc-ignore-finegrained-supply-chain-verify` shows that Kyverno created a **dedicated webhook for this policy**, carrying its `failurePolicy` and namespace selector. After switching to `Fail` it became `ivpol.validate.kyverno.svc-fail-finegrained-supply-chain-verify [Fail]`.

### 5.3 Background-scan errors caused by DNS (4 and 8 Dec 2026)

**DNS search-domain leak.** The first Audit run admitted correctly, but the background scans of both pods ended in `error`:

```
x509: certificate is valid for *.ibroadcast.com ... not ghcr.io
```

Cause: pfSense DHCP gave the nodes the search domain `home.net`. Pods inherit the node's search list together with `ndots:5`, so Go's resolver in Kyverno tried `ghcr.io.home.net` first. `home.net` is a **real public domain**; the query was answered and Kyverno connected to someone else's server. (busybox `nslookup` returned the right address, because it does not apply the search list the same way.)

Fix: changed the DHCP domain to `home.arpa` (reserved for home networks by RFC 8375, never resolvable on the internet), renewed the leases, and moved worker-2 to a static netplan configuration with no search domain (worker-3 was already static). After a Kyverno restart, pod `resolv.conf` contains only the cluster search domains:

```
search sc-test.svc.cluster.local svc.cluster.local cluster.local
nameserver 10.96.0.10
options ndots:5
```

**Stale error after a power outage.** After an unplanned power cut (all nodes, etcd healthy afterwards, no alarms), one background scan reported `dial tcp: lookup ghcr.io: i/o timeout`: the scan ran seconds after the restart, before CoreDNS answered. DNS from pods on every node then resolved `ghcr.io` correctly. Background scans repeat only periodically, so the stale result stayed until the pod was recreated, which gave PASS.

### 5.4 `failurePolicy`: scaling Kyverno to zero removes enforcement

The plan was to make Kyverno unavailable with `kubectl scale deploy kyverno-admission-controller --replicas=0` and compare `Ignore` with `Fail`. With **both** settings, the unsigned pod and the signed pod in `sc-test` were **created**. Reading the v1.20.0 source explained it:

- `pkg/utils/runtime/utils.go`, `IsGoingDown()` (line 88) returns `true` when the deployment is being deleted **or `Spec.Replicas == 0`**;
- `pkg/webhooks/server.go`, `cleanup()` (line 358) then deletes **all** Kyverno-managed validating and mutating webhook configurations, and its leases;
- on scale-up, Kyverno recreates them.

So scaling to zero does not make Kyverno "unavailable": it **switches admission control off**, and `failurePolicy` never applies because the API server has no webhook to call.

> **Finding:** anyone allowed to scale or delete `kyverno-admission-controller` can disable image verification, and `failurePolicy: Fail` does not prevent it. Mitigations: restrict RBAC on the `kyverno` namespace (deployments `scale`/`update`/`delete`) and on `validatingwebhookconfigurations`; alert on deletion of webhook configurations from the API server audit log.

Also from the source: the webhook that validates **Kyverno policies themselves** uses `FailurePolicy: &fail` (`pkg/controllers/webhook/controller.go`, line 721), so policies can only be changed while the admission controller is running.

A valid fail-closed test (keep replicas at 1, block traffic to the pod with a NetworkPolicy so the webhook call times out) is listed as an open item.

---

## 6. Evidence files

In `docs/evidence/layer4/`:

| File | Content |
|---|---|
| `00-policy.yaml` | Policy as applied in Audit mode (8 Dec) |
| `01-policyreports.txt`, `02-policyreports.yaml` | PolicyReports for T1 (PASS) and T2 (FAIL) |
| `03-test-pods.txt` | Test pods and their image references |
| `04-deny-tests.txt` | D2 and D3 denials, D1/D4 running, policy mode |
| `05-failurepolicy-ignore.txt`, `05-failurepolicy-fail.txt` | Scale-to-zero runs (section 5.4) |
| `06-audit-t3-t4.txt` | PolicyReports after adding T3 and T4 |
| `07-dns-after-outage.txt` | etcd health, DNS checks per node, stale timeout error |
| `ivpol-supply-chain.yaml` | Final policy (copy of `k8s/kyverno/ivpol-supply-chain.yaml`) |

---

## 7. Lessons learned

- **Upgrade the cluster before adding policy engines.** The current admission API needed Kubernetes ≥ 1.34; a seven-minor upgrade was the real first step of this layer.
- **Never let a kubelet run ahead of the API server.** One skipped `kubeadm upgrade apply` broke every restarted pod. Gate each round on `kubectl version`.
- **Read upgrade notes for stateful components.** etcd's "3.5.32 or later before 3.6" rule is easy to miss and not enforced by kubeadm.
- **DNS search domains leak into pods.** A real public domain as the LAN search domain plus `ndots:5` sent registry lookups to a third party. Use `home.arpa` or no search domain.
- **PASS is not proof of verification.** An image outside `matchImageReferences` produces a vacuous PASS.
- **Separate FAIL from ERROR.** A FAIL is always enforced under `Deny`; an error only with `failurePolicy: Fail`.
- **Test the failure mode you mean to test.** Scaling the admission controller to zero removes its webhooks instead of making them fail.
- **Scope first, widen later.** The namespace selector made `Deny` and `Fail` safe to try on a cluster that also runs other workloads.
- **Classic PATs only for GHCR, and log out afterwards.** `docker login` stored the token unencrypted in `config.json`; it was removed and the token deleted after the push.

---

## 8. Open items

| # | Item | Why |
|---|---|---|
| 1 | Fail-closed test with a deny-all-ingress NetworkPolicy on the admission controller (replicas stay at 1) | Prove that `Fail` denies, and `Ignore` admits, when the webhook times out |
| 2 | RBAC review and audit alert for Kyverno deployments and webhook configurations | Close the scale-to-zero bypass (section 5.4) |
| 3 | Decide `mutateDigest`, `verifyDigest`, `required` | Pin tags to digests; reject images Kyverno did not check |
| 4 | Decide how to treat third-party images (wider glob, second policy, or allow-list) | Today only `ghcr.io/ste777v6/supply-chain*` is verified |
| 5 | Widen the namespace scope (deployment namespaces via GitOps) and add `PolicyException` handling | Move from test namespace to real workloads |
| 6 | Spread CoreDNS across nodes (both replicas run on worker-1) | DNS is a hard dependency of image verification |
| 7 | Static IPs on master and worker-1, then move the pfSense DHCP range away from .112–.115 | Node IPs must never change; worker-2 and worker-3 are already static |
| 8 | Regenerate `/etc/machine-id` on worker-3 (same DUID as worker-2, cloned VM); confirm unique `product_uuid` | Duplicate machine IDs confuse DHCP and systemd tooling |
| 9 | Cluster hygiene: containerd `sandbox_image` 3.8 → 3.10.1, `/etc/crictl.yaml` endpoint, duplicate Docker apt source, containerd 2 before Kubernetes 1.36 | Follow-ups from the upgrade |
| 10 | Delete the test package `supply-chain-unsigned` and the test pods when Layer 4 testing is finished | Cleanup |

---

## 9. References

- [Kyverno: ImageValidatingPolicy](https://kyverno.io/docs/policy-types/image-validating-policy/)
- Kyverno v1.20.0 source (commit `f666af06e9bd310c7e730f1523c0430e90371a89`): [`pkg/image/verification/evaluator/policy.go`](https://github.com/kyverno/kyverno/blob/v1.20.0/pkg/image/verification/evaluator/policy.go), [`pkg/cel/libs/imageverify/impl.go`](https://github.com/kyverno/kyverno/blob/v1.20.0/pkg/cel/libs/imageverify/impl.go), [`pkg/utils/runtime/utils.go`](https://github.com/kyverno/kyverno/blob/v1.20.0/pkg/utils/runtime/utils.go), [`pkg/webhooks/server.go`](https://github.com/kyverno/kyverno/blob/v1.20.0/pkg/webhooks/server.go), [`pkg/controllers/webhook/controller.go`](https://github.com/kyverno/kyverno/blob/v1.20.0/pkg/controllers/webhook/controller.go), CRD `config/crds/policies.kyverno.io/policies.kyverno.io_imagevalidatingpolicies.yaml`
- [Kubernetes version skew policy](https://kubernetes.io/releases/version-skew-policy/)
- [etcd: upgrade 3.5 to 3.6](https://etcd.io/docs/v3.6/upgrades/upgrade_3_6/)
- [RFC 8375: Special-Use Domain 'home.arpa.'](https://www.rfc-editor.org/rfc/rfc8375)
- [GitHub: Working with the Container registry](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry) (classic PAT, `write:packages`)
- [Docker: `docker image push --platform`](https://docs.docker.com/reference/cli/docker/image/push/)
