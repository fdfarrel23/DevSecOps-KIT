# Signing guide

The pipeline signs **the digest** that passed every gate, never a tag. It then
verifies that signature from the registry using only public material. That is
the same check your cluster or deploy tooling will run.

| Mode | Works on | Secrets in CI | Public transparency log | Choose it when |
|---|---|---|---|---|
| `key` (PEM) | any GitLab | encrypted key + password | off by default | self-managed GitLab, private registries |
| `key` (KMS URI) | any GitLab | KMS credentials only | off by default | the key must never leave an HSM/KMS |
| `keyless` | gitlab.com | none | always (Rekor) | public projects on gitlab.com |

## Key mode, option 1: let cosign create the CI/CD variables

```bash
export GITLAB_TOKEN=<token with api scope>       # one-off, from your workstation
cosign generate-key-pair gitlab://<group>/<project>
```

cosign writes `COSIGN_PRIVATE_KEY`, `COSIGN_PUBLIC_KEY` and `COSIGN_PASSWORD`
straight into the project's CI/CD variables. The names match what the pipeline
expects. Then mark them **Protected** in the UI.

For many projects, use `gitlab://<group>` instead to create group-level
variables once.

## Key mode, option 2: generate locally

```bash
cosign generate-key-pair            # writes cosign.key (encrypted) + cosign.pub
```

| Item | Where it goes |
|---|---|
| `cosign.key` | CI/CD Variable `COSIGN_PRIVATE_KEY`, type **File**, Protected. Then delete the local copy, or keep it in your secret manager. |
| password | CI/CD Variable `COSIGN_PASSWORD`, Masked + Protected |
| `cosign.pub` | commit it to the repo root (`DSP_COSIGN_PUBLIC_KEY_FILE`) |

## Key mode, option 3: KMS / Vault Transit

Set `COSIGN_PRIVATE_KEY` to a KMS URI. No PEM and no password are needed:

| Backend | Value | Credentials (CI/CD Variables) |
|---|---|---|
| HashiCorp Vault Transit | `hashivault://dsp-signing` | `VAULT_ADDR`, `VAULT_TOKEN` |
| AWS KMS | `awskms:///arn:aws:kms:<region>:<acct>:key/<id>` | AWS credentials or OIDC role |
| GCP KMS | `gcpkms://projects/<p>/locations/<l>/keyRings/<r>/cryptoKeys/<k>` | GCP workload identity |
| Azure Key Vault | `azurekms://<vault>.vault.azure.net/<key>` | Azure credentials |

Export the public key once with `cosign public-key --key <uri> > cosign.pub`.
Commit it, or set it as `COSIGN_PUBLIC_KEY`.

## Keyless mode (gitlab.com)

Set `DSP_COSIGN_MODE: "keyless"`. The job requests a GitLab OIDC token
(`id_tokens`, audience `sigstore`) and Fulcio issues a short-lived certificate
bound to the pipeline identity. Verification checks:

- issuer: `DSP_COSIGN_OIDC_ISSUER` (default `$CI_SERVER_URL`)
- identity: `DSP_COSIGN_IDENTITY_REGEXP` (default: any pipeline of this project)

Keyless signatures are recorded in the **public** Rekor log. Repository and
digest names become public. Do not use keyless for private images.

## Transparency log and privacy

In key mode `DSP_COSIGN_TLOG_UPLOAD: "false"` (the default) keeps signatures
out of public Rekor. Verification then needs `--insecure-ignore-tlog=true`. The
pipeline adds it automatically, and your admission policy must do the same
(e.g. Kyverno `rekor.ignoreTlog: true`).

## Verify manually

```bash
cosign verify \
  --key cosign.pub --insecure-ignore-tlog=true \
  -a dsp.commit=<full commit sha> \
  registry.example.com/team/app@sha256:<digest>
```

Every signature carries three annotations: `dsp.commit`, `dsp.ref`, `dsp.pipeline`.

## Key rotation

1. Generate the new pair and publish **both** public keys to verifiers (admission policy accepts either).
2. Switch `COSIGN_PRIVATE_KEY` / `COSIGN_PASSWORD` to the new key.
3. After every running image has been re-signed or redeployed, remove the old public key from verifiers.
