# Changelog

All notable changes to this project are documented here.
Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) · Versioning: [SemVer](https://semver.org/).

A **major** version is any change that can turn a passing pipeline red without
a config change (new default gate, renamed variable, removed job).

## [1.0.0] - 2026-12-10

### Added
- Secret detection (Gitleaks): MR-diff or full-history scope, redacted report.
- SAST (SonarQube/SonarCloud): server-side quality gate, optional branch/MR analysis.
- IaC and Dockerfile misconfiguration (Checkov) with a JUnit report.
- SCA: CycloneDX source SBOM (Trivy) and a Dependency-Track gate on unsuppressed findings.
- Multi-arch build (buildx and QEMU) to any OCI registry, with a registry-backed cache. The image digest is exported as a dotenv.
- Image vulnerability scan (Trivy) for each platform, by digest.
- cosign signing by digest after all gates pass: key, KMS URI or keyless (gitlab.com).
- In-pipeline signature verification bound to the commit annotation.
- Gate contract: `enforce` / `warn` / `off`, with exit code 3 for "passed with warnings". A machine-readable `dsp-summary-<tool>.json` is written per gate.
- `variable.yml` as the single configuration file.
- Single-file bundle for `include: remote`.
