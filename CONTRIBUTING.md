# Contributing

Thanks for taking the time to improve DevSecOps Pipeline for GitLab.

## Reporting a bug

Open an issue and fill in the template. Include your GitLab version, the runner type (shared or self-managed, and its Docker executor settings), the failing job name and the relevant log lines. Remove tokens, registry URLs and private project names before you paste anything.

## Suggesting a change

For anything bigger than a typo or a small fix, open an issue first so we can agree on the approach before you write code.

## Pull requests

Keep each pull request focused on one change. The pipeline logic lives under templates/. After you change anything there, run sh scripts/bundle.sh and commit the regenerated dist/ folder, because CI checks that dist/ is fresh. Settings belong in variable.yml, never in the templates. Mention user-visible changes in CHANGELOG.md.

## Security issues

Do not open a public issue for a vulnerability. Follow SECURITY.md instead.
