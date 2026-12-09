# Layer 3 — Build on `main`: SBOM, gate, signature, provenance

**Repository:** [ste777V6/supply-chain](https://github.com/ste777V6/supply-chain)
**Workflow:** `.github/workflows/L3-supply-chain.yml` (named `supply-chain.yml` until 3 Dec 2026; see section 4.6)
**Trigger:** every push to `main` (each merged PR), or a manual run
**Status:** implemented and verified. Latest green run: L3-supply-chain #3 on commit `f18604a` (after the rename, section 4.6). First clean run: [run 47081255170](https://github.com/ste777V6/supply-chain/actions/runs/47081255170) on commit `a109f59` (3 Dec 2026), both jobs green.

---

## 1. Purpose

Layer 2 decides whether code may be merged. Layer 3 turns the merged code into a **release candidate** that anyone can check without trusting the pipeline:

- a container image, identified only by its **digest**;
- an **SBOM** of exactly that image;
- a **vulnerability gate** on that SBOM;
- a **signature** and a signed **SLSA build provenance**, both tied to this workflow's identity;
- a **verify job** that checks everything the way a consumer (later Kyverno) will.

| Layer | Where | Output |
|---|---|---|
| 1. Commit | Laptop hooks | Clean commits |
| 2. Pull request | GitHub checks + rulesets | Mergeable code |
| **3. Build on `main`** | **GitHub Actions** | **Signed, attested image digest** |
| 4. Admission | Kubernetes (Kyverno) | Only verified images run |

---

## 2. Design: build once, gate the pushed digest

The first version built the image **twice**: once locally to scan, and again to push and sign. The signed SBOM then described a different build from the pushed image. The current design builds **once**:

1. Build and **push** the image, tagged only with the commit SHA (no `latest`).
2. Every later step uses the **digest** the push returned, never a tag.
3. Syft reads the image **from GHCR by digest**, so the SBOM describes the exact image that is signed.
4. If the Grype gate fails, the job stops **before signing**. The image stays in GHCR **unsigned**, and Layer 4 will reject unsigned images. The signature is therefore the proof that the image passed the gate.

![Layer 3 flow and artifacts](evidence/layer3/layer3-flow-a4.png)

Printable version: [`layer3-flow-a4.pdf`](evidence/layer3/layer3-flow-a4.pdf).

---

## 3. Steps and pinned tools

All actions are pinned to a full commit SHA. Tool versions are pinned separately, because a Dependabot bump of the action does not change a pinned tool version (section 7).

| # | Step | Action (pinned tag) | Tool | Output goes to |
|---|---|---|---|---|
| 1 | Build and push | `docker/build-push-action` v7.4.0 | BuildKit | GHCR: image + BuildKit provenance (unsigned) |
| 2 | SBOM, SPDX | `anchore/sbom-action` v0.24.4 | Syft v1.57.2 | Workflow artifact `sbom.spdx.json` |
| 3 | SBOM, CycloneDX | `anchore/sbom-action` v0.24.4 | Syft v1.57.2 | Workflow artifact `sbom.cdx.json` (for Dependency-Track) |
| 4 | Gate | `anchore/scan-action` v7.4.3 | Grype v0.122.1 | Pass / fail (`--fail-on high --only-fixed`) |
| 5 | Upload results | `github/codeql-action/upload-sarif` v4.39.5 | — | Code scanning, category `grype-main` |
| 6 | Readable table | `anchore/scan-action` v7.4.3 | Grype v0.122.1 | Job log (never fails) |
| 7 | Sign | `sigstore/cosign-installer` v4.1.4 | cosign v3.1.5 | GHCR (signature), Rekor (log entry) |
| 8 | Provenance | `actions/attest` v4.2.2 | — | GitHub attestations + GHCR + Rekor |
| 9 | SBOM attestation | `actions/attest` v4.2.2 | — | GitHub attestations + GHCR + Rekor |
| 10 | Verify (separate job) | cosign v3.1.5, `gh attestation verify` | — | Pass / fail |

Grype is not pinned in the workflow, so it follows the scan-action default (v0.122.1 in v7.4.3).

---

## 4. Evidence — run 47081255170

Full logs: [`01-build-scan-sign-log.txt`](evidence/layer3/01-build-scan-sign-log.txt), [`02-verify-log.txt`](evidence/layer3/02-verify-log.txt).

### 4.1 One build, one digest

```
docker buildx build ... --attest type=provenance,mode=max,... \
  --tag ghcr.io/ste777v6/supply-chain:a109f59ec2e0fe6576c1817dd721ef0c056403e4 --push .
#18 exporting manifest sha256:54d76c76...           (image manifest)
#18 exporting attestation manifest sha256:ce19822f... (BuildKit provenance)
#18 exporting manifest list sha256:60e937ac...       (index = the released digest)
```

The released digest is the **image index**:

`ghcr.io/ste777v6/supply-chain@sha256:60e937acfafe377bda04331f6455a9e6f3a26a133ab965499505bd8703018d76`

It is an index rather than a single manifest because, in a public repository, `build-push-action` adds BuildKit provenance (`mode=max`) automatically. That provenance is **unsigned**; the signed provenance comes from step 8.

### 4.2 Syft scanned the pushed digest, not a local build

```
syft scan registry:ghcr.io/ste777v6/supply-chain@sha256:60e937ac... -o spdx-json
syft scan registry:ghcr.io/ste777v6/supply-chain@sha256:60e937ac... -o cyclonedx-json
```

The `registry:` source means Syft pulled the image from GHCR. Both SBOMs and the signature refer to the same digest.

### 4.3 Grype gate passed

`grype ... --fail-on high --only-fixed sbom:sbom.spdx.json` reported **17 findings, none High or Critical**, so the gate passed:

| Package | Installed | Fix available | Findings | Highest severity |
|---|---|---|---|---|
| python (runtime binary) | 3.12.16 | Only in 3.13+ or later lines | 14 | Medium |
| libzstd1 (deb) | 1.5.7+dfsg-1 | 1.5.7+dfsg-1+deb13u1 | 1 | Low |
| login.defs, passwd (deb) | 1:4.17.4-2 | 1:4.17.4-2+deb13u1 | 2 (same CVE) | Medium |

No Flask, Gunicorn or other Python library has a known fixable vulnerability.

**Triage notes (not yet investigated):**

- The 14 `python` findings have type `UnknownPackage`: Syft found the interpreter binary, not a distro or PyPI package, so Grype matched it by CPE. The "fixed in" versions belong to newer minor lines (3.13, 3.14, 3.15, 3.16), so it is not yet clear whether a 3.12 fix exists. To check before accepting: the CPython 3.12 changelog for each CVE. Candidates for a VEX statement or a move to a newer Python line.
- The Debian findings have fixes in `deb13u1`. They disappear when the `python:3.12-slim` base image is rebuilt upstream and our image is rebuilt.

### 4.4 Signature and attestations

| Output | Evidence from the log |
|---|---|
| cosign signature | `Pushing signature to: ghcr.io/ste777v6/supply-chain` |
| SLSA provenance | [Rekor log index 4226953337](https://search.sigstore.dev?logIndex=4226953337) · [GitHub attestation 75706467](https://github.com/ste777V6/supply-chain/attestations/75706467) · in GHCR as `sha256:a2a8b0ab…` |
| SBOM attestation | [Rekor log index 4226953959](https://search.sigstore.dev?logIndex=4226953959) · [GitHub attestation 75706537](https://github.com/ste777V6/supply-chain/attestations/75706537) · in GHCR as `sha256:dc12de8f…` |

Both attestations were "signed using certificate from Public Good Sigstore instance", as GitHub documents for public repositories.

### 4.5 Verify job

`cosign verify` with the certificate identity pinned to `supply-chain.yml@refs/heads/main` (the workflow's name at the time) succeeded and reported three verified entries for the digest:

| Type | Meaning |
|---|---|
| `https://sigstore.dev/cosign/sign/v1` | The cosign signature |
| `https://slsa.dev/provenance/v1` | The SLSA provenance attestation |
| `https://spdx.dev/Document/v2.3` | The SPDX SBOM attestation |

cosign checked each one against the certificate authority and the Rekor entry ("verified offline"). Both `gh attestation verify` steps (provenance with `--signer-workflow`, SBOM with `--predicate-type`) also succeeded.

### 4.6 Workflow rename: identity pinning caught it

On 3 Dec 2026 the workflow file was renamed from `supply-chain.yml` to `L3-supply-chain.yml` (with the other workflows, to match the layer names). Keyless signing puts the workflow's **file path** into the certificate identity, so every signature and attestation made after the rename carries a new identity. The verify job, which still expected the old name, rejected them.

| Run | Trigger | cosign verify | Provenance verify (`gh --signer-workflow`) | Cause |
|---|---|---|---|---|
| [47114048568](https://github.com/ste777V6/supply-chain/actions/runs/47114048568) | PR #22 merged (rename) | ❌ | not reached | Identity still `supply-chain.yml` |
| [47136630250](https://github.com/ste777V6/supply-chain/actions/runs/47136630250) | PR #23 merged | ✅ | ❌ | `--signer-workflow` still `supply-chain.yml` |
| L3-supply-chain #3 (commit `f18604a`) | PR #24 merged | ✅ | ✅ | Both references updated; both jobs green in 2m 49s |

cosign's error named both values ([`03-verify-rename-cosign.txt`](evidence/layer3/03-verify-rename-cosign.txt)):

```
expected SAN value "https://github.com/ste777V6/supply-chain/.github/workflows/supply-chain.yml@refs/heads/main",
got "https://github.com/ste777V6/supply-chain/.github/workflows/L3-supply-chain.yml@refs/heads/main"
```

`gh attestation verify` only reported `Error: verifying with issuer "sigstore.dev"` ([`04-verify-rename-gh.txt`](evidence/layer3/04-verify-rename-gh.txt)). The cause was the same mismatch, found by reading the workflow on `main`: the second reference had not been updated.

Run #3 released `ghcr.io/ste777v6/supply-chain@sha256:a5e264c67111107f157753b11d92794a938a05db88def52d6885d66cf349901e`, with [attestation 75858163](https://github.com/ste777V6/supply-chain/attestations/75858163) and [attestation 75858220](https://github.com/ste777V6/supply-chain/attestations/75858220), and all three verify steps passed against the new identity:

![Run #3 summary: both jobs green](evidence/layer3/05-run3-green-summary.png)

Images built in both failed runs were still signed and attested, by the new identity. Only the check failed, which is the intended behaviour: a verifier accepts one exact signing workflow, not "anything from this repository".

---

## 5. Where each artifact lives

| Artifact | GHCR | GitHub attestations | Workflow artifacts | Code scanning | Rekor (public) |
|---|---|---|---|---|---|
| Image | ✅ | | | | |
| cosign signature | ✅ | | | | ✅ |
| SLSA provenance (signed) | ✅ | ✅ | | | ✅ |
| SBOM attestation (SPDX, signed) | ✅ | ✅ | | | ✅ |
| `sbom.spdx.json` | | | ✅ | | |
| `sbom.cdx.json` | | | ✅ | | |
| Grype SARIF | | | | ✅ | |
| BuildKit provenance (unsigned) | ✅ | | | | |

Everything a cluster needs to admit the image (signature + both attestations) is in GHCR next to the image, so Kyverno will not need access to GitHub's API.

---

## 6. Hardening already in the image

From the `Dockerfile` on `main`:

- Multi-stage build; the runtime stage has **no pip** (uninstalled, symlink removed).
- Dependencies installed into a venv created **without pip**.
- Runs as **non-root** user `10001`.

---

## 7. Lessons learned

- **Build once.** Scanning one build and signing another makes the SBOM attestation describe a different artifact.
- **Use the digest everywhere.** Tags can move; the digest is what is scanned, signed, attested and (later) deployed.
- **A failed gate must leave the image unsigned,** so admission can reject it without extra tooling.
- **Dependabot bumps actions, not pinned tools.** After sbom-action v0.24.4 (default Syft v1.57.2) and cosign-installer v4.1.4 (default cosign v3.1.5), the explicit `syft-version` and `cosign-release` pins had to be raised by hand.
- **Group CodeQL updates.** Dependabot first bumped only `codeql-action/init` (PR #18). CodeQL refuses mixed versions in one workflow ("All steps in a workflow that use `github/codeql-action` must use the same version"), so the PR failed and the ruleset blocked it. A `codeql-action` group in `dependabot.yml` produced one PR (#20) that moved `init`, `analyze` and `upload-sarif` together.
- **The workflow file name is part of the signing identity.** Renaming `supply-chain.yml` broke both verify steps, in two separate runs, because each had its own hard-coded reference. When renaming, search all workflows (`Select-String -Path .github\workflows\*.yml -Pattern 'workflows/supply-chain.yml'`), the docs and the admission policy, and change them together.
- **Error messages differ by tool.** cosign printed the expected and the actual identity; `gh attestation verify` printed only the issuer. Read the verifier's configuration when the message is vague.
- **Check Dependabot SHAs against the tag.** Each Dependabot PR was checked with `git ls-remote` before merging.

---

## 8. Open items

| # | Item | Why |
|---|---|---|
| 1 | Pin the base image by digest (`python:3.12-slim@sha256:…`) and enable Dependabot's `docker` ecosystem | The tag is resolved at build time; a digest pin makes builds reproducible and base updates reviewable |
| 2 | Triage the 14 `python` runtime findings (CPython 3.12 changelog) and record decisions as OpenVEX | Decide fix, accept or not affected |
| 3 | Send `sbom.cdx.json` to Dependency-Track (in-cluster job, to rediscuss) | Continuous matching of new CVEs against released images |
| 4 | Decide whether to keep BuildKit's unsigned provenance (`provenance: false` would remove it) | Avoid two provenance documents with different trust levels |
| 5 | Fix the `# v4.39.2 (from v1)` comments on the two `upload-sarif` lines in `L2-pr-security_SAST_SBOM.yml` | Dependabot updated the SHA but not the non-standard comment |
| 6 | Layer 4: Kyverno policy verifying the signature and both attestations for `L3-supply-chain.yml@refs/heads/main` | Enforce all of the above at admission. Images signed before the rename carry the old identity and will not match |

---

## 9. References

- [Docker: GitHub Actions attestations](https://docs.docker.com/build/ci/github-actions/attestations/) (provenance defaults)
- [GitHub: Artifact attestations](https://docs.github.com/en/actions/concepts/security/artifact-attestations) (public vs private Sigstore instance)
- [Sigstore overview](https://docs.sigstore.dev/about/overview/) (Fulcio, Rekor)
- [Dependabot options reference: groups](https://docs.github.com/en/code-security/reference/supply-chain-security/dependabot-options-reference)
- Source code read for this layer: `anchore/sbom-action` v0.24.3/v0.24.4 (`src/SyftVersion.ts`, registry source), `anchore/scan-action` v7.4.3 (`GrypeVersion`), `sigstore/cosign` v3.1.4 (`sign.go`, default Fulcio/Rekor URLs), `github/codeql-action` v4.39.5 (`config-utils.ts`)
