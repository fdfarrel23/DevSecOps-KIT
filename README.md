<div align="center">

# DevSecOps Pipeline for GitLab

**Scan → build → scan again → sign → verify. One include, one config file, gates that actually block.**

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
![GitLab CI](https://img.shields.io/badge/GitLab_CI-16.0%2B-FC6D26?logo=gitlab)
![Version](https://img.shields.io/badge/version-1.0.0-informational)
![Signing](https://img.shields.io/badge/signing-cosign-2E7D32)

</div>

---
## See it run

**Passing: every stage green**

![All stages green](docs/images/pipeline-green.png)

**Blocked: the gate stops the pipeline before sign and verify**

![Gate blocks a leaked secret](docs/images/pipeline-blocked.png)

![Gate summary](docs/images/gate-summary.png)

*Self-test on gitlab.com: scan, build, image scan, sign, verify.*

---
Most "DevSecOps templates" run six scanners, set every job to `allow_failure: true`, and call
it security. This one is opinionated the other way:

- **Gates block by default.** Every scanner maps to one contract: `enforce`, `warn` or `off`. You loosen it on purpose, per tool, in one file.
- **Only gated images get signed.** cosign signs the **digest** after the image passed its own vulnerability scan. With every gate enabled and in `enforce`, a valid signature means "this exact artifact passed this pipeline". In `warn` or `off`, the pipeline continues and signs even when there are findings.
- **One file to configure.** Every setting lives in [`variable.yml`](variable.yml). Templates contain logic, never configuration.
- **No vendor lock.** Any OCI registry (GitLab, Harbor, ECR, GAR, ACR, Docker Hub), multi-arch by default, KMS-backed keys supported.

## Pipeline

```mermaid
flowchart LR
    subgraph S["scan · every MR, branch and tag"]
        GL["Gitleaks<br/><sub>secrets</sub>"]
        SQ["SonarQube<br/><sub>SAST</sub>"]
        CK["Checkov<br/><sub>IaC + Dockerfile</sub>"]
        SB["Trivy fs<br/><sub>CycloneDX SBOM</sub>"]
    end
    SB --> DT["Dependency-Track<br/><sub>SCA gate</sub>"]
    subgraph R["release refs only · main + tags"]
        B["buildx<br/><sub>multi-arch push</sub>"] --> T["Trivy image<br/><sub>per platform</sub>"]
        T --> SG["cosign sign<br/><sub>by digest</sub>"] --> V["cosign verify<br/><sub>bound to commit</sub>"]
    end
    S --> R
    DT --> R
```

## Controls

| Stage | Control | Fails the pipeline when | Evidence | NIST SSDF¹ |
|---|---|---|---|---|
| `scan` | **Gitleaks**: secret detection (MR diff or full history) | any unallowlisted secret | `gitleaks-report.json` (redacted) | PS.1 |
| `scan` | **SonarQube**: SAST and quality gate | server-side quality gate = FAILED | `sonar.log` | PW.7 |
| `scan` | **Checkov**: IaC and Dockerfile misconfiguration | any failed check not skipped | JUnit report | PW.9 |
| `scan` | **Trivy fs**: CycloneDX SBOM of the source | SBOM cannot be produced | `sbom.cdx.json` | PS.3 |
| `analyze` | **Dependency-Track**: SCA on the SBOM | unsuppressed Critical/High above threshold | `dtrack-findings.json` | RV.1 |
| `build` | **buildx**: multi-arch build and push | build fails | digest → `build.env` | PS.2 |
| `image-scan` | **Trivy image**: OS and library CVEs per platform | any finding at `DSP_TRIVY_SEVERITY` (by default, only those with a fix available) | `trivy-image-<platform>.json` | RV.1 |
| `sign` | **cosign sign**: by digest, with commit, ref and pipeline annotations | signing fails | signature in registry | PS.2 |
| `verify` | **cosign verify**: public key or identity, bound to the commit | signature missing or invalid | `cosign-verify.json` | PS.2 |

<sub>¹ Practices the control helps evidence. Running a pipeline is not compliance by itself.</sub>

Every gated job also writes `dsp-summary-<tool>.json` (`tool`, `status`, `mode`, `detail`, `job_url`, `commit`, `generated_at`).
Feed it to your dashboard, SIEM or audit store.

## Quickstart

**Requirements:** GitLab 16.0+ (self-managed or gitlab.com). A Docker-executor runner; the build job needs `privileged = true` for Docker-in-Docker. SonarQube and Dependency-Track are enabled by default and need your own servers; disable them in `variable.yml` if you have none.

> **Runner note:** the build job expects TLS Docker-in-Docker, which needs a runner volume for /certs/client. On runners without it, and on gitlab.com shared runners, the build can fail with "Docker daemon not reachable" or a buildx TLS error. If that happens, override the build job to use plain-TCP Docker-in-Docker; see [docs/troubleshooting.md](docs/troubleshooting.md).

### 1. Include the templates

Import this repository into your GitLab instance (recommended: you own and review what runs with your secrets). Then add to `.gitlab-ci.yml`:

```yaml
include:
  - project: "<group>/devsecops-pipeline"
    ref: "v1.0.0"                       # pin a tag, never a branch
    file: "/templates/pipeline.yml"
  - local: "variable.yml"
```

<details>
<summary>No import? Use the single-file bundle from GitHub</summary>

```yaml
include:
  - remote: "https://raw.githubusercontent.com/fdfarrel23/DevSecOps-KIT/v1.0.0/dist/devsecops-pipeline.yml"
  - local: "variable.yml"
```
A remote include runs with your CI secrets. Pin a tag and review the diff before every upgrade.
</details>

### 2. Copy and edit `variable.yml`

Copy [`variable.yml`](variable.yml) to your repository root. For a typical project you change about five values:

```yaml
SONAR_HOST_URL: "https://sonarqube.example.com"
DTRACK_URL: "https://dtrack.example.com"
DSP_REGISTRY: "harbor.example.com"                       # default: GitLab registry
DSP_IMAGE_REPOSITORY: "harbor.example.com/team/my-service"
DSP_REGISTRY_USER: "robot$$team+ci"                      # $ is written as $$
```

### 3. Add secrets (CI/CD Variables → Masked)

| Variable | For |
|---|---|
| `SONAR_TOKEN` | SonarQube |
| `DTRACK_API_KEY` | Dependency-Track |
| `DSP_REGISTRY_PASSWORD` | registry, if not the GitLab registry |
| `COSIGN_PRIVATE_KEY`, `COSIGN_PASSWORD` | signing (key mode) |

Do not mark `SONAR_TOKEN` or `DTRACK_API_KEY` as **Protected**: merge request pipelines need them. Mark the other secrets Protected only if `main` and your release tags are protected.

The fastest way to get the signing material:

```bash
GITLAB_TOKEN=<api token> cosign generate-key-pair gitlab://<group>/<project>
```

### 4. Push

MRs run the `scan` and `analyze` stages. `main` and tags also run `build`, `image-scan`, `sign` and `verify`.

## Gate semantics

| Mode | Gate fails → | Job status | Pipeline |
|---|---|---|---|
| `enforce` | exit 1 | ❌ failed | stops |
| `warn` | exit 3 (`allow_failure: exit_codes: [3]`) | ⚠️ passed with warnings | continues |
| `off` | exit 0 | ✅ passed (finding still reported) | continues |

`DSP_GATE_MODE` sets the default. `DSP_<TOOL>_MODE` overrides it per scanner. A tool that **crashes** always exits 1, in every mode: "the scanner did not run" never counts as "no findings".

A typical brownfield rollout: start everything in `warn`, burn down the backlog, then switch tools to `enforce` one at a time.

### Accepting a risk

| Scanner | Mechanism |
|---|---|
| Gitleaks | `.gitleaksignore` (fingerprints) or `.gitleaks.toml` |
| Checkov | inline `# checkov:skip=CKV_X:reason`, `.checkov.yaml`, `DSP_CHECKOV_SKIP_CHECKS` |
| Dependency-Track | audit the finding as *suppressed* in DT (preferred), or `.devsecops/dtrack-exclude.txt` |
| Trivy | `.trivyignore`, or `.trivyignore.yaml` with `expired_at` |

These work, but they are per-repo and unaudited. If you need owners, approvals, expiry enforced across every scanner, and a report an auditor accepts, see **[Pro](#free-vs-pro)**.

## Signing

| Mode | Use when |
|---|---|
| `key` with a PEM key | self-managed GitLab, private images |
| `key` with a KMS URI (`hashivault://`, `awskms://`, `gcpkms://`, `azurekms://`) | the private key must never exist in CI |
| `keyless` | gitlab.com. Sigstore OIDC, no secrets at all |

In key mode, signatures stay out of the public Rekor log by default (`DSP_COSIGN_TLOG_UPLOAD: "false"`), so private image names and digests are never published. Details, rotation and manual verification: **[docs/signing.md](docs/signing.md)**.

## Design decisions

- **Digest everywhere.** Build exports `DSP_IMAGE_REF=repo@sha256:…`. Scan, sign and verify never touch a mutable tag.
- **Sign after scan, verify after sign.** In `enforce` mode, the signature is a claim that the gates passed. The verify step proves that a consumer can check the claim with public material only.
- **No retries on gate failures.** Jobs retry infrastructure failures (`runner_system_failure`, `api_failure`, …), never `script_failure`. A red gate is a signal, not a flake.
- **Provenance attestations are off by default.** They add `unknown/unknown` entries to the image index, which several registries and scanners mishandle. Opt in with `DSP_BUILD_PROVENANCE`.
- **Fail fast on config.** Every job validates its required variables and names exactly what is missing and where to set it.
- **Least surprise for secrets.** Secrets are only read from CI/CD Variables. They are passed via stdin (`--password-stdin`) or `env://`, and never placed on a command line.

## Configuration reference

[`variable.yml`](variable.yml) is the reference. Every variable is commented in place, grouped into:
`0 secrets (names only)` · `1 global` · `2 switches & per-tool modes` · `3 Gitleaks` · `4 SonarQube` · `5 Checkov` ·
`6 SBOM + Dependency-Track` · `7 registry & naming` · `8 build` · `9 image scan` · `10 sign & verify`.

Precedence follows GitLab: project/group CI/CD Variables > `variable.yml`. Override per project without forking.

## Free vs Pro

Free is the complete pipeline for a repository, and that will not change. **Pro** is for platform and security teams running it across **many** repositories under audit.

| | Free | Pro |
|---|:---:|:---:|
| Gitleaks, SonarQube, Checkov, SBOM, Dependency-Track, Trivy | ✅ | ✅ |
| Multi-arch build, any OCI registry | ✅ | ✅ |
| cosign sign + verify (key, KMS, keyless) | ✅ | ✅ |
| `enforce` / `warn` / `off` gates, `variable.yml` | ✅ | ✅ |
| **Policy-as-code per environment**: dev warns, prod blocks; repos cannot weaken it | | ✅ |
| **Central policy repo**: one `policy.yml` governs every project | | ✅ |
| **Risk exceptions with expiry**: owner, ticket, approver, max duration; expired = blocking again | | ✅ |
| **Audit report per pipeline**: JSON + HTML evidence, optional immutable archive | | ✅ |
| **Kubernetes admission**: Kyverno / Sigstore policy-controller, rollout playbook | | ✅ |
| **Multi-repo onboarding**: bulk MR script, Renovate-driven upgrades | | ✅ |
| Commercial license and support | | ✅ |

**Sample Pro audit report**, generated by a real pipeline run. Project, registry and user names are masked.

![Pro audit report: summary and gates](docs/images/pro-audit-report-1.png)

![Pro audit report: findings and evidence](docs/images/pro-audit-report-2.png)


→ **Get Pro:** [DevSecOps Pipeline Pro for GitLab](https://buy.polar.sh/polar_cl_FvPzE18bryEtB0wpTsntxstOcUUnhUvXgaOOA3tWSyr)

## Contributing and security

Issues and MRs are welcome. Run `sh scripts/bundle.sh` after changing anything under `templates/` (CI checks that `dist/` is fresh).
Report vulnerabilities privately; see [SECURITY.md](SECURITY.md).

## License

[MIT](LICENSE). Third-party tools keep their own licenses: Gitleaks (MIT), SonarScanner (LGPL-3.0), Checkov (Apache-2.0),
Trivy (Apache-2.0), Dependency-Track (Apache-2.0), cosign (Apache-2.0), BuildKit (Apache-2.0).
