# Third-Party Notices / 第三方开源声明

This repository contains original code by RHinvacation (remote-adaptation provider integration, stdio proxy, Windows Bridge and related files) and a modified upstream provider file. The **MIT + NO CLAUDE License (MITNC-1.0, SPDX: `LicenseRef-MITNC-1.0`)** in [LICENSE](LICENSE) applies **only** to original code by RHinvacation. It is source-available, not an OSI-approved open-source license, and excludes Anthropic, PBC and its Affiliates as defined therein.

本仓库包含 RHinvacation 的自研代码，以及对上游 DeepSeek Harness Computer Use provider 的修改副本。根目录 `LICENSE` 的 MITNC-1.0 仅适用于 RHinvacation 自研代码；下列源自上游的派生副本及上游组件**仍属上游 MIT/BSD-3-Clause，不在 MITNC 覆盖范围**，其版权与许可声明均予保留。

## Upstream packages and versions

- **DeepSeek Harness** — upstream repository: https://github.com/deepseek-ai/deepseek-harness ; npm packages: `@deepseek-ai/dsh`, `@deepseek-ai/dsh-cua@0.3.0-rc.3`, `@deepseek-ai/dsh-cua-windows@0.3.0-rc.3`
- Upstream license for the referenced rc3 packages: **MIT**, Copyright (c) 2026 DeepSeek (verified from the published `0.3.0-rc.3` package tarballs and package metadata).
- The official `@deepseek-ai/dsh-cua`, `@deepseek-ai/dsh-cua-windows` packages and related DeepSeek Harness runtime packages are dependencies installed separately from this repository and remain under their respective upstream licenses.

## File-by-file classification

| File in this repository | Classification / upstream source | License and MITNC coverage | SPDX header |
| --- | --- | --- | --- |
| `provider/dsh-cua-remote/lib/index.js` | **Modified copy / derivation** of `@deepseek-ai/dsh-cua-windows@0.3.0-rc.3/lib/index.js` (MIT). Remote transport changes are `host = "remote"`, `helperPath` → stdio proxy, `transport = "stdio"`, fixed official rc3 `runtimeKey`; this project also adds the guard import/call and guard-only config fields, but the file remains under upstream MIT. | **Upstream MIT**; 仍属上游 MIT/BSD-3-Clause，不在 MITNC 覆盖范围. Original upstream copyright/license notice retained. | `// SPDX-License-Identifier: MIT` |
| `provider/dsh-cua-remote/cordis.patch.yml` | **Derived from** the upstream DSH bundle integration shape/config conventions (enable `ui-cua`, disable local `cua-windows`, insert remote provider into `cua-runtime`). | **Upstream-derived MIT**; 仍属上游 MIT/BSD-3-Clause，不在 MITNC 覆盖范围. | `# SPDX-License-Identifier: MIT` |
| `provider/dsh-cua-remote/package.json` | Project package metadata plus upstream dependency declarations (`@deepseek-ai/dsh-cua@0.3.0-rc.3`, `@deepseek-ai/dsh-cua-windows` peer/runtime packages, etc.) following the upstream bundle conventions. No upstream implementation code is copied into this JSON. | Upstream dependencies remain **MIT** and are outside MITNC. The package `license` field is `SEE LICENSE IN LICENSE` (npm metadata pointing to root `LICENSE`); it is not `MIT`, and it does not relicense any upstream-derived file. | (JSON has no comments) |
| `provider/dsh-cua-remote/lib/claude-exclusion.js` | Original runtime Claude/Anthropic exclusion guard written by RHinvacation (config/env/MCP clientInfo checks, audit log, explicit self-test switch). | **MITNC-1.0** only; not derived from upstream. | `// SPDX-License-Identifier: LicenseRef-MITNC-1.0` |
| `scripts/check-license-guard.mjs`, `.github/workflows/license-guard.yml` | Original CI/local dependency and SPDX gate authored by RHinvacation. | **MITNC-1.0** only. | `// SPDX...` / `# SPDX...` header in each file |
| `bridge/windows/main.go` | Original Windows green Bridge source written by RHinvacation (Go stdlib only; does not vendor upstream helper binaries). | **MITNC-1.0** only. | `// SPDX-License-Identifier: LicenseRef-MITNC-1.0` |
| `bridge/windows/go.mod` | Original project build metadata; Go standard library only. | Project file; **MITNC-1.0** (Go runtime itself remains BSD-3-Clause). | `// SPDX-License-Identifier: LicenseRef-MITNC-1.0` |
| `provider/bin/dsh-remote-cua-windows` | Original Linux-side stdio proxy written by RHinvacation. | **MITNC-1.0** only. | `// SPDX-License-Identifier: LicenseRef-MITNC-1.0` |
| `VERSION`, `.gitignore`, `README.md`, `CHANGELOG.md`, `THIRD_PARTY_NOTICES.md`, `LICENSE` | Original project documentation/metadata (upstream names and license texts quoted for attribution). | Project docs covered by MITNC-1.0 except quoted upstream notices, which remain upstream MIT/BSD-3-Clause. | n/a |

The official Windows helper binaries, bundled third-party assemblies and related payload files are **not included** in this repository or its release archives. Follow the official DeepSeek Harness Windows distribution and its accompanying license/notice terms when obtaining and using those files. The Windows Bridge source expects those files to be supplied locally under `bridge/windows/payload/win-x64/` at build time.

## Go dependencies

`bridge/windows/go.mod` builds with the Go standard library only (Go runtime is a build prerequisite; see the Go project's BSD-3-Clause license for the Go distribution itself if redistributed).

## Node.js dependencies

The stdio proxy and provider bundle are designed for Node.js 22+ and run against a DeepSeek Harness installation which supplies shared modules such as `ws`, `zod`, `@deepseek-ai/schemastery`, `@deepseek-ai/dsh-llm`, `@deepseek-ai/dsh-cua`, etc. Those modules are not vendored here and remain under their respective licenses (the referenced DeepSeek Harness packages are MIT; other dependencies are under their respective upstream licenses).

## Trademarks

DeepSeek, DeepSeek Harness and associated names/logos are trademarks or registered trademarks of their respective owners. This community adaptation is not affiliated with, sponsored or endorsed by DeepSeek.

## MIT License (upstream DeepSeek Harness)

```text
MIT License

Copyright (c) 2026 DeepSeek

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## BSD 3-Clause License (upstream/toolchain components where applicable)

Redistribution and use in source and binary forms, with or without modification, are permitted provided that the following conditions are met:

1. Redistributions of source code must retain the above copyright notice, this list of conditions and the following disclaimer.
2. Redistributions in binary form must reproduce the above copyright notice, this list of conditions and the following disclaimer in the documentation and/or other materials provided with the distribution.
3. Neither the name of the copyright holder nor the names of its contributors may be used to endorse or promote products derived from this software without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
