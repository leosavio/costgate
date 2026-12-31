# Security

## Scope

costgate reads a Terraform/OpenTofu plan locally and prices it against embedded snapshots of the
public AWS Price List. It needs no AWS credential and makes no call to an AWS account.

| Area | What costgate does |
|---|---|
| Plan input | reads `terraform show -json` from a file or stdin, in the process only; it is never sent anywhere |
| Network | the only network call is `costgate pricing refresh`, which downloads the public [Price List Bulk API](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/price-changes.html) (no credential, no account data). The `diff` gate makes no network call |
| Credentials | none. costgate never reads, stores or prints an AWS credential |
| Snapshot integrity | each embedded snapshot carries a `sha256` the loader verifies; a hand-edited snapshot is rejected |
| Telemetry | none. The binary sends nothing; adoption is measured only on the landing page and through the GitHub API by the maintainer |

## Supported versions

Fixes go to the latest release only. Versions 0.1.0 to 0.3.0 were built with Go 1.27.1 and carry
standard-library vulnerabilities fixed in 0.3.1.

## Automated checks

`govulncheck`, `zizmor`, CodeQL, Dependabot and secret scanning run on every change and weekly. The
list of checks, the findings so far and how to repeat them on a release are in
[docs/security-analysis.md](docs/security-analysis.md).

## Reporting a vulnerability

Use GitHub's private vulnerability reporting on this repository (**Security** → **Report a
vulnerability**). Do not open a public issue for a security problem. You will get an answer within
7 days.
