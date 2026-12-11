# Security Policy

## Reporting a vulnerability

Please **do not** open a public issue for security problems in these templates.
Instead, email **<security-contact@example.com>** with:

- the affected file(s) and version (`VERSION` or git tag),
- a description of the issue and its impact,
- steps to reproduce, or a proof of concept if you have one.

You will receive an acknowledgement within 3 business days. We aim to ship a fix
within 30 days for high-impact issues and will credit you in the changelog
unless you prefer otherwise.

## Scope

In scope: logic in `templates/` and `dist/` that could leak secrets, weaken or
bypass a gate, sign an image that did not pass the gates, or execute untrusted
input.

Out of scope: vulnerabilities in the upstream tools themselves (Gitleaks,
SonarQube, Checkov, Trivy, Dependency-Track, cosign, BuildKit). Report those
upstream.

## Supported versions

Only the latest minor release of the current major version receives security fixes.
