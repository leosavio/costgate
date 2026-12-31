# Changelog

All notable changes to this project are documented here. Versions follow
[Semantic Versioning](https://semver.org). Release notes with verification steps are on the
[GitHub releases](https://github.com/leosavio/costgate/releases) page; versions before 0.3.1 are
documented there.

## 0.3.1 — 2026-12-31

- Refreshed the embedded price snapshots of every region from the public AWS Price List Bulk API
  (as of 2026-12-24): new instance families (g7, c6id, i9g, m8i) and EKS Auto Mode management-hour
  rates. Prices were added only; none removed or changed.
- Built with Go 1.27.5, which clears 14 standard-library vulnerabilities reachable from the code at
  Go 1.27.1 (net/http and its HTTP/2 client, crypto/tls, crypto/x509, net/textproto,
  encoding/json). See [docs/security-analysis.md](docs/security-analysis.md).
- Added the `security` workflow (`govulncheck` and `zizmor`, on every change and weekly) and
  Dependabot for `gomod`. The install-smoke workflow no longer uses the `workflow_run` trigger or
  `GITHUB_ENV` (zizmor `dangerous-triggers` and `github-env`); the release workflow dispatches it.
