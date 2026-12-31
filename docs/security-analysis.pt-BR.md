# Análise de segurança

> Tradução de [security-analysis.md](security-analysis.md). Em caso de divergência, vale a versão em inglês.

[English](security-analysis.md)

Esta página lista as checagens de segurança que rodam no costgate, como repeti-las numa release que
você baixou e todos os achados até agora, com o que foi feito sobre cada um. O que o costgate lê,
envia e nunca armazena, e como reportar uma vulnerabilidade, estão no [SECURITY.md](../SECURITY.md).

Os resultados abaixo são datados. As checagens continuam rodando no CI, e a aba **Security** do
repositório mostra os alertas abertos no momento.

## Checagens

| Checagem | Encontra | Quando roda | Bloqueia |
|---|---|---|---|
| [`govulncheck`](https://go.dev/doc/security/vuln/) v1.10.0 ([`security.yml`](../.github/workflows/security.yml)) | vulnerabilidades conhecidas da base de vulnerabilidades do Go, na biblioteca padrão e em módulos, que o código do costgate alcança (grafo de chamadas) | todo pull request, todo push na `main`, semanalmente | sim, em qualquer vulnerabilidade alcançável |
| [`zizmor`](https://docs.zizmor.sh/) 1.33.1 ([`security.yml`](../.github/workflows/security.yml)) | fraquezas em GitHub Actions: permissões, gatilhos perigosos, injeção de template, arquivos de ambiente, actions sem pin | todo pull request, todo push na `main`, semanalmente | sim, em qualquer achado |
| CodeQL (configurações do repositório, default setup) | análise estática do código Go e dos workflows | todo pull request, todo push na `main`, semanalmente | alertas no pull request e em **Security** |
| Alertas e atualizações de segurança do Dependabot | advisories dos módulos do `go.mod` e das actions | continuamente | abre um pull request com a correção |
| Atualizações de versão do Dependabot ([`dependabot.yml`](../.github/dependabot.yml)) | módulos (`gomod`) e actions mais novos | semanalmente | abre um pull request |
| Secret scanning e push protection | credenciais commitadas no repositório | a cada push | um push com segredo detectado é recusado |
| `gofmt`, `go vet`, `staticcheck` ([`ci.yml`](../.github/workflows/ci.yml)) | formatação e padrões de bug | todo pull request, todo push na `main` | sim |
| Matriz de testes nativa ([`ci.yml`](../.github/workflows/ci.yml)) | os goldens byte a byte em linux/macOS × amd64/arm64, e o `pricing verify` dos snapshots embutidos | todo pull request, todo push na `main` | sim |
| [`install-smoke.yml`](../.github/workflows/install-smoke.yml) | uma release publicada instala e roda a partir do tap do Homebrew, do `go install` e do tarball assinado nas quatro plataformas | após cada release, semanalmente | sim |

Os achados da biblioteca padrão dependem da versão do Go que compila o binário, que é a linha `go`
do [`go.mod`](../go.mod) (todos os workflows a leem). Um advisory novo do Go faz falhar a execução
semanal do `govulncheck` mesmo sem mudança aqui; a correção é subir o toolchain e fazer uma release.

## Cadeia de suprimentos

- Toda action é fixada num SHA de commit. Os workflows usam `contents: read` por padrão; só o job
  de release (`contents: write`, `id-token: write`), o job que dispara o install smoke
  (`actions: write`) e o job de atualização de preços (`contents: write`, `pull-requests: write`)
  recebem mais.
- Os arquivos de release são compilados com `CGO_ENABLED=0`, `-trimpath`,
  `-ldflags "-s -w -buildid="` e metadados fixos no arquivo (nomes ordenados, mtime fixo, owner 0).
  O `checksums.txt` é assinado com cosign keyless (Sigstore, GitHub OIDC); o README mostra como
  verificar um arquivo.
- A fórmula do Homebrew fixa cada arquivo por `sha256`. O workflow de release atualiza o
  [leosavio/homebrew-tap](https://github.com/leosavio/homebrew-tap) com uma deploy key que só
  escreve nesse repositório.
- Os snapshots de preço só são atualizados pelo `costgate pricing refresh`, a partir da Price List
  Bulk API pública; o workflow de atualização abre um pull request com um diff de preços auditável,
  e o loader verifica o `sha256` de cada snapshot.

## Repetir as checagens numa release

```sh
v=0.3.1
gh release download "v${v}" -R leosavio/costgate -p "costgate_${v}_linux_amd64.tar.gz"
tar -xzf "costgate_${v}_linux_amd64.tar.gz" costgate
go version costgate                                     # Go toolchain the binary was built with
go run golang.org/x/vuln/cmd/govulncheck@v1.10.0 -mode binary ./costgate
```

A partir de um clone, `go run golang.org/x/vuln/cmd/govulncheck@v1.10.0 -show verbose ./...` também
lista vulnerabilidades em módulos que o código não chama.

## Achados

### 2026-12-31, versão 0.3.1 (antes da correção, compilada com Go 1.27.1)

| Ferramenta | Achado | Resultado |
|---|---|---|
| `govulncheck` | 14 vulnerabilidades da biblioteca padrão alcançáveis com Go 1.27.1, em `net/http`, no cliente HTTP/2, `crypto/tls`, `crypto/x509`, `net/textproto` e `encoding/json`, pela atualização de preços (`internal/catalog/refresh.go`, `Fetcher.get` → `http.Client.Do`): GO-2026-7052, GO-2026-7051, GO-2026-7049, GO-2026-7038, GO-2026-6859, GO-2026-6809, GO-2026-6617, GO-2026-6613, GO-2026-6611, GO-2026-6610, GO-2026-6608, GO-2026-6607, GO-2026-6605, GO-2026-6603. Corrigidas do Go 1.27.2 ao 1.27.5 | corrigido na 0.3.1: compilada com Go 1.27.5 |
| `govulncheck` | mais 7 em pacotes importados da biblioteca padrão e em módulos requeridos, não chamadas pelo código | corrigido na 0.3.1: Go 1.27.5 |
| `zizmor` | 4 × `github-env` (escritas em `GITHUB_ENV` no `install-smoke.yml`) e `dangerous-triggers` (o gatilho `workflow_run` do `install-smoke.yml`) | corrigido na 0.3.1: o workflow de release dispara o smoke, os valores passam por outputs de step |

As versões 0.1.0 a 0.3.0 têm as vulnerabilidades da biblioteca padrão acima. Atualize para a 0.3.1
ou mais nova.

### 2026-12-31, versão 0.3.1 (depois da correção, compilada com Go 1.27.5)

| Ferramenta | Resultado |
|---|---|
| `govulncheck` no código-fonte, `-show verbose` | nenhuma vulnerabilidade |
| `zizmor` nos workflows | nenhum achado |
