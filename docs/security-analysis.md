# Security analysis

[Português](security-analysis.pt-BR.md)

This page lists the security checks that run on costgate, how to repeat them on a release you
downloaded, and every finding so far with what was done about it. What costgate reads, sends and
never stores, and how to report a vulnerability, are in [SECURITY.md](../SECURITY.md).

Results below are dated. The checks keep running in CI, and the repository's **Security** tab shows
the alerts open right now.

## Checks

| Check | Finds | Runs | Blocks |
|---|---|---|---|
| [`govulncheck`](https://go.dev/doc/security/vuln/) v1.10.0 ([`security.yml`](../.github/workflows/security.yml)) | known vulnerabilities from the Go vulnerability database, in the standard library and in modules, that costgate's code reaches (call graph) | every pull request, every push to `main`, weekly | yes, on any reachable vulnerability |
| [`zizmor`](https://docs.zizmor.sh/) 1.33.1 ([`security.yml`](../.github/workflows/security.yml)) | GitHub Actions weaknesses: permissions, dangerous triggers, template injection, environment files, unpinned actions | every pull request, every push to `main`, weekly | yes, on any finding |
| CodeQL (repository settings, default setup) | static analysis of the Go code and the workflows | every pull request, every push to `main`, weekly | alerts on the pull request and in **Security** |
| Dependabot alerts and security updates | advisories for the modules in `go.mod` and for the actions | continuously | opens a pull request with the fix |
| Dependabot version updates ([`dependabot.yml`](../.github/dependabot.yml)) | newer modules (`gomod`) and actions | weekly | opens a pull request |
| Secret scanning and push protection | credentials committed to the repository | on every push | a push with a detected secret is rejected |
| `gofmt`, `go vet`, `staticcheck` ([`ci.yml`](../.github/workflows/ci.yml)) | formatting and bug patterns | every pull request, every push to `main` | yes |
| Native test matrix ([`ci.yml`](../.github/workflows/ci.yml)) | the goldens byte for byte on linux/macOS × amd64/arm64, and `pricing verify` of the embedded snapshots | every pull request, every push to `main` | yes |
| [`install-smoke.yml`](../.github/workflows/install-smoke.yml) | a published release installs and runs from the Homebrew tap, `go install` and the signed tarball on the four platforms | after every release, weekly | yes |

The standard-library findings depend on the Go version that builds the binary, which is the `go`
line of [`go.mod`](../go.mod) (every workflow reads it). A new Go advisory fails the weekly
`govulncheck` run even without a change here; the fix is a toolchain bump and a release.

## Supply chain

- Every action is pinned to a commit SHA. Workflows default to `contents: read`; only the release
  job (`contents: write`, `id-token: write`), the job that dispatches the install smoke
  (`actions: write`) and the price-refresh job (`contents: write`, `pull-requests: write`) get
  more.
- Release archives are built with `CGO_ENABLED=0`, `-trimpath`, `-ldflags "-s -w -buildid="` and
  fixed archive metadata (sorted names, fixed mtime, owner 0). `checksums.txt` is signed with
  cosign keyless (Sigstore, GitHub OIDC); the README shows how to verify an archive.
- The Homebrew formula pins each archive by `sha256`. The release workflow updates
  [leosavio/homebrew-tap](https://github.com/leosavio/homebrew-tap) with a deploy key that can
  write to that repository only.
- The price snapshots are refreshed only by `costgate pricing refresh` from the public Price List
  Bulk API; the refresh workflow opens a pull request with an auditable price diff, and the loader
  verifies each snapshot's `sha256`.

## Repeat the checks on a release

```sh
v=0.3.1
gh release download "v${v}" -R leosavio/costgate -p "costgate_${v}_linux_amd64.tar.gz"
tar -xzf "costgate_${v}_linux_amd64.tar.gz" costgate
go version costgate                                     # Go toolchain the binary was built with
go run golang.org/x/vuln/cmd/govulncheck@v1.10.0 -mode binary ./costgate
```

From a clone, `go run golang.org/x/vuln/cmd/govulncheck@v1.10.0 -show verbose ./...` also lists
vulnerabilities in modules the code does not call.

## Findings

### 2026-12-31, version 0.3.1 (before the fix, built with Go 1.27.1)

| Tool | Finding | Outcome |
|---|---|---|
| `govulncheck` | 14 standard-library vulnerabilities reachable with Go 1.27.1, in `net/http`, the HTTP/2 client, `crypto/tls`, `crypto/x509`, `net/textproto` and `encoding/json`, through the price refresh (`internal/catalog/refresh.go`, `Fetcher.get` → `http.Client.Do`): GO-2026-7052, GO-2026-7051, GO-2026-7049, GO-2026-7038, GO-2026-6859, GO-2026-6809, GO-2026-6617, GO-2026-6613, GO-2026-6611, GO-2026-6610, GO-2026-6608, GO-2026-6607, GO-2026-6605, GO-2026-6603. Fixed in Go 1.27.2 to 1.27.5 | fixed in 0.3.1: built with Go 1.27.5 |
| `govulncheck` | 7 more in imported standard-library packages and required modules, not called by the code | fixed in 0.3.1: Go 1.27.5 |
| `zizmor` | 4 × `github-env` (writes to `GITHUB_ENV` in `install-smoke.yml`) and `dangerous-triggers` (the `workflow_run` trigger of `install-smoke.yml`) | fixed in 0.3.1: the release workflow dispatches the smoke, values pass through step outputs |

Versions 0.1.0 to 0.3.0 carry the standard-library vulnerabilities above. Upgrade to 0.3.1 or later.

### 2026-12-31, version 0.3.1 (after the fix, built with Go 1.27.5)

| Tool | Result |
|---|---|
| `govulncheck` on the source, `-show verbose` | no vulnerabilities |
| `zizmor` on the workflows | no findings |
