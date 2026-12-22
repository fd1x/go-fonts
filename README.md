# go-fonts

> Go module embedding the FD1x typefaces, one package per family.

## Table of Contents

<!-- TOC -->
- [go-fonts](#go-fonts)
  - [Table of Contents](#table-of-contents)
  - [Requirements](#requirements)
    - [Development requirements](#development-requirements)
  - [Usage](#usage)
    - [Install](#install)
    - [Packages](#packages)
  - [Notes](#notes)
    - [Licensing](#licensing)
    - [Sizes](#sizes)
    - [Development](#development)
  - [Author Information](#author-information)
  - [License](#license)
<!-- TOC -->

## Requirements

- Go `v1.27.5` or [newer](https://go.dev/dl/).

### Development requirements

- Task `v3.55.0` or [newer](https://taskfile.dev/docs/installation).
- Go `v1.27.5` or [newer](https://go.dev/dl/), for `task test`.
- golangci-lint `v2.16.0` or [newer](https://golangci-lint.run/welcome/install/), for `task lint`.
- govulncheck `v1.11.0` or [newer](https://pkg.go.dev/golang.org/x/vuln/cmd/govulncheck), for `task lint`.
- Vale `v3.32.0` or [newer](https://vale.sh/docs/install), for `task lint`.
- markdownlint-cli `v0.50.1` or [newer](https://github.com/igorshubovych/markdownlint-cli), for `task lint`.
- yamllint `v1.38.0` or [newer](https://github.com/adrienverge/yamllint), for `task lint`.
- shellcheck `v0.12.0` or [newer](https://github.com/koalaman/shellcheck#installing), for `task lint`.
- Node.js `v26.15.0` or [newer](https://nodejs.org/en/download), for `task lint`, which installs stylelint and ESLint into `tooling`.
- Semgrep `v1.189.0` or [newer](https://semgrep.dev/docs/getting-started/quickstart), for `task semgrep`.

## Usage

### Install

```shell
go get github.com/fd1x/go-fonts
```

### Packages

```go
import "github.com/fd1x/go-fonts/inter"

data := inter.Regular   // []byte — raw TTF
fsys := inter.FS        // embed.FS — for walking or extracting
```

Static families export one `[]byte` per weight. Variable families export a
single `Variable` and leave axis selection to the caller.

| Package | Family | Exports |
|---|---|---|
| `barlowcondensed` | `Barlow Condensed` | `SemiBold`, `Bold` |
| `courierprime` | `Courier Prime` | `Regular`, `Italic`, `Bold` |
| `crimsontext` | `Crimson Text` | `Regular`, `Italic`, `Bold`, `BoldItalic` |
| `ebgaramond` | `EB Garamond` | `Regular`, `Italic`, `Bold`, `BoldItalic` |
| `ibmplexmono` | `IBM Plex Mono` | `Regular`, `Italic`, `Bold` |
| `inter` | `Inter` | `Regular`, `Medium`, `SemiBold`, `Bold`, `Italic` |
| `jetbrainsmono` | `JetBrains Mono` | `Variable` (`wght`) |
| `lato` | `Lato` | `Regular`, `Italic`, `Bold`, `BoldItalic` |
| `oswald` | `Oswald` | `Variable` (`wght`) |
| `roboto` | `Roboto` | `Variable` (`wdth`, `wght`) |
| `robotoslab` | `Roboto Slab` | `Regular`, `Bold` |
| `specialelite` | `Special Elite` | `Regular` |

Every package also exports `FS embed.FS` covering that family's TTF files.

## Notes

Each family is its own package, so a consumer compiles in only the bytes it asks
for rather than the whole set. The fonts are TTF because the consumers
rasterize text into images; a browser wants woff2 and should not use this module.

### Licensing

The Go code in this repository is Apache 2.0 — see [LICENSE](LICENSE).

The embedded typefaces are third-party and keep their own licences, either the
SIL Open Font License 1.1 or the Apache License 2.0 depending on the family.
Each package directory carries the full licence text next to its TTF files
(`OFL.txt` or `LICENSE.txt`), and [LICENSE-FONTS](LICENSE-FONTS) indexes them
with the copyright notice read from each font's own metadata.

Both licences permit redistribution and embedding in applications, including
commercial ones, **provided the copyright notice and licence text stay with the
font files**. Keep those files in place when vendoring a package.

The fonts here are unmodified upstream releases. `Lato` carries the Reserved
Font Name `Lato`, so leave it that way — under OFL 1.1 clause 3 a modified
version may not use the reserved name.

### Sizes

Go has no partial module fetch, so `go get` retrieves every family whichever one
you import — 9.1 MB of TTF, about 4.5 MB as the module zip. What the per-package
split saves is binary size: only the families you actually import are embedded.

| Package | Embedded |
|---|---|
| `lato` | 2.6 MB |
| `ebgaramond` | 2.0 MB |
| `inter` | 2.0 MB |
| `roboto` | 477 KB |
| `ibmplexmono` | 468 KB |
| `crimsontext` | 435 KB |
| `robotoslab` | 247 KB |
| `courierprime` | 219 KB |
| `barlowcondensed` | 214 KB |
| `jetbrainsmono` | 183 KB |
| `oswald` | 168 KB |
| `specialelite` | 162 KB |
| **total** | **9.1 MB** |

Figures are uncompressed TTF bytes. They drift when a family is upgraded and
nothing enforces them.

### Development

```shell
task test
task lint
```

See [AGENTS.md](AGENTS.md) for conventions and
[CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request.

## Author Information

This module is maintained by the contributors listed on [GitHub](https://github.com/fd1x/go-fonts/graphs/contributors).

## License

Licensed under the Apache License, Version 2.0 (the "License").

You may obtain a copy of the License at [apache.org/licenses/LICENSE-2.0](http://www.apache.org/licenses/LICENSE-2.0).

Unless required by applicable law or agreed to in writing, software distributed under the License is distributed on an _"AS IS"_ basis, without WARRANTIES or conditions of any kind, either express or implied.

See the License for the specific language governing permissions and limitations under the License.

<!-- fd1x README format v1.6 -->
