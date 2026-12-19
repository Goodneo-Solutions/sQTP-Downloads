# sQTP Downloads

Official downloads for the Superroute sQTP project. This repository distributes
command-line tools and verification files. It contains no SDK or protocol source.

[Browse all releases](https://github.com/Goodneo-Solutions/sQTP-Downloads/releases) · [sQTP on Superroute](https://superroute.ca/sqtp) · [Download Center](https://admin.superroute.ca/download#sqtp)

## Choose a build

| System | Processor | File suffix |
|---|---|---|
| Windows | Intel or AMD 64-bit | windows-x64.zip |
| macOS | Apple silicon | macos-arm64.zip |
| macOS | Intel | macos-x64.zip |
| Linux | Intel or AMD 64-bit | linux-x64.zip |
| Linux | ARM 64-bit | linux-arm64.zip |

Use the named ZIP under **Assets**. GitHub's automatic source archives contain
only this download repository. A release marked **Pre-release** is for
evaluation in a controlled environment. Check the release notes for limitations.

## Verify before extracting

Download the manifest from the same release. Compare the SHA-256 of your
ZIP with its entry in the manifest. Stop if the filename, size or digest differs.

| Shell | Command |
|---|---|
| Windows PowerShell | `Get-FileHash -Algorithm SHA256 .\FILE.zip` |
| macOS | `shasum -a 256 FILE.zip` |
| Linux | `sha256sum FILE.zip` |

A matching checksum detects accidental changes. For publisher verification,
use an independently trusted copy of the publisher certificate and the
corresponding signed .sqi file. Do not import certificates from an unverified
download as a new trust anchor.

## 中文

这里是 sQTP 的统一官方下载仓库。请在 [版本列表](https://github.com/Goodneo-Solutions/sQTP-Downloads/releases)
中选择系统和处理器对应的 ZIP 文件，下载后按上表核对校验值。标记为
Pre-release 的版本仅供受控环境测试。GitHub 自动生成的源码压缩包不含可执行程序。
