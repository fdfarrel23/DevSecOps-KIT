# Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `required variable(s) not set: X` | X is empty | Non-secret: set it in `variable.yml`. Secret: CI/CD Variables. Protected variables are only exposed on protected branches and tags. |
| Job is orange: "passed with warnings" | A gate failed in `warn` mode (exit 3) | Intended. Switch the tool to `enforce` when the backlog is clean. |
| `Docker daemon not reachable` | Runner not privileged, or the DinD service failed | Docker executor with `privileged = true`; check the `docker` service log in the job. |
| `exec format error` during a multi-arch build | QEMU handlers missing | The job registers binfmt for non-native platforms automatically. Make sure `DSP_BINFMT_IMAGE` can be pulled. |
| Harbor login fails with a robot account | `$` in `robot$name` was expanded by GitLab | In `variable.yml` write `robot$$name`. In CI/CD Variables, untick "Expand variable reference". |
| Registry rejects the build cache | Registry does not accept cache manifests | Already mitigated with `image-manifest=true,oci-mediatypes=true`. Otherwise set `DSP_BUILD_CACHE: "false"`. |
| Scanner shows `unknown/unknown` platform entries | Provenance attestations in the index | Keep `DSP_BUILD_PROVENANCE: "false"` (default). |
| Dependency-Track `upload rejected` | API key permissions | Team needs BOM_UPLOAD, PROJECT_CREATION_UPLOAD, VIEW_PORTFOLIO, VIEW_VULNERABILITY. |
| Dependency-Track `analysis timeout` | Large SBOM or busy DT | Raise `DSP_DTRACK_TIMEOUT`. |
| SonarQube "branch analysis not supported" | Community Edition | Keep `DSP_SONAR_BRANCH_ANALYSIS: "false"`. |
| cosign: `no matching signatures` in verify | Wrong public key, or tlog mismatch | Public key must match `COSIGN_PRIVATE_KEY`. If you enabled `DSP_COSIGN_TLOG_UPLOAD`, keep it consistent. |
| cosign keyless: `no OIDC token` | Not on gitlab.com, or `id_tokens` unsupported | Keyless needs gitlab.com (Fulcio trusts its issuer). Use key or KMS mode on self-managed. |
| Build/sign jobs never appear | Ref is not a release ref | Adjust `DSP_RELEASE_BRANCHES` (regex) or `DSP_RELEASE_ON_TAGS`. |
| My `stages:` broke the pipeline | Your list replaced ours | Include `scan, analyze, build, image-scan, sign, verify` in your list. |
| Air-gapped / mirrored images | Default images come from public registries | Point every `DSP_*_IMAGE` variable at your mirror. Trivy also needs its DB mirrored (`TRIVY_DB_REPOSITORY`). |

## Build job fails on Docker-in-Docker TLS

The build job uses TLS Docker-in-Docker (DOCKER_HOST tcp://docker:2376, certificates in /certs/client). That needs a runner configured with a /certs/client volume. Without it you see "Docker daemon not reachable". On the gitlab.com shared runners the build can instead fail with "could not create a builder instance with TLS data loaded from environment".

Either add the volume to the runner (volumes = ["/certs/client", "/cache"] in config.toml), or override the job with plain-TCP Docker-in-Docker in your .gitlab-ci.yml, after the include:

```yaml
dsp-build-image:
  variables: {DOCKER_HOST: "tcp://docker:2375", DOCKER_TLS_CERTDIR: "", DOCKER_TLS_VERIFY: "", DOCKER_CERT_PATH: ""}
```
