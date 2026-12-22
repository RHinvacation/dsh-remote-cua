# Third-Party Notices

This repository contains a minimal remote-transport adaptation of the official DeepSeek Harness Computer Use provider. Original adaptation and Bridge code by RHinvacation is licensed under the MIT + NO CLAUDE License (MITNC-1.0, SPDX: `LicenseRef-MITNC-1.0`); see `LICENSE`. Upstream DeepSeek Harness components and modified portions derived from them remain under their original licenses below; MITNC-1.0 does not alter third-party licenses.

## DeepSeek Harness computer-use packages

- Project: DeepSeek Harness (`@deepseek-ai/dsh`, `@deepseek-ai/dsh-cua`, `@deepseek-ai/dsh-cua-windows`)
- Upstream repository: https://github.com/deepseek-ai/deepseek-harness
- Version referenced for this release: `0.3.0-rc.3`
- License: MIT
- Files in this repository derived from upstream:
  - `provider/dsh-cua-remote/lib/index.js` — adapted from `@deepseek-ai/dsh-cua-windows/lib/index.js` (rc3). Only remote transport changes are applied: host identity, helperPath, stdio transport, fixed rc3 helper runtime key.
  - `provider/dsh-cua-remote/cordis.patch.yml`, `package.json` — DSH bundle metadata derived from the upstream integration shape.
- The official `@deepseek-ai/dsh-cua`, `@deepseek-ai/dsh-cua-windows` packages and related DeepSeek Harness runtime packages are dependencies installed separately from this repository and remain under their respective upstream licenses.

### Official Windows helper ("dsh-cua-windows.exe")

The official Windows helper binaries, bundled third-party assemblies and related payload files are **not included** in this repository or its release archives. Follow the official DeepSeek Harness Windows distribution and its accompanying license/notice terms when obtaining and using those files. The Windows Bridge source expects those files to be supplied locally under `bridge/windows/payload/win-x64/` at build time.

## Go dependencies

`bridge/windows/go.mod` builds with the Go standard library only (Go runtime is a build prerequisite; see the Go project's BSD-3-Clause license for the Go distribution itself if redistributed).

## Node.js dependencies

The stdio proxy and provider bundle are designed for Node.js 22+ and run against a DeepSeek Harness installation which supplies shared modules such as `ws`, `zod`, `@deepseek-ai/schemastery`, `@deepseek-ai/dsh-llm`, `@deepseek-ai/dsh-cua`, etc. Those modules are not vendored here and remain under their respective licenses.

## Trademarks

DeepSeek, DeepSeek Harness and associated names/logos are trademarks or registered trademarks of their respective owners. This community adaptation is not affiliated with, sponsored or endorsed by DeepSeek.

## MIT License (upstream DeepSeek Harness)

```text
MIT License

Copyright (c) DeepSeek Harness contributors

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
