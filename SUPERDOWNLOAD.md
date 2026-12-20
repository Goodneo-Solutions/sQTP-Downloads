# SuperDownload 0.2.0 · Desktop and CLI · Developer preview

[Choose a platform](https://superroute.ca/sqtp?lang=en#superdownload) · [Release assets](https://github.com/Goodneo-Solutions/sQTP-Downloads/releases/tag/superdownload-v0.2.0) · [Test coverage](https://github.com/Goodneo-Solutions/sQTP-Downloads/releases/download/superdownload-v0.2.0/TEST-RESULTS.md)

The desktop restores eligible unfinished jobs on hold. Use Retry for interrupted tasks. Jobs containing credentials, special permissions or unsupported options may be excluded. Preserve the original archive to reuse content in future signed updates. Updates are saved for manual installation.

The desktop CLI supports sqget check-release VERSION and sqget self-update VERSION --reuse ORIGINAL_ARCHIVE -o NEW_ARCHIVE for newer matching packages. The signed manifest is fetched separately. A full package transfer requires explicit permission. The verified index cache has a soft 512 MiB limit. Use sqget cache list --json and sqget cache trim BYTES --yes to inspect and trim it.

Use your browser to download the 0.2.0 packages from GitHub. The desktop and Rust CLI also recognize official SuperDownload package and .sqi links for new releases. They verify the signed manifest before downloading package data. Android system downloads do not use this feature. The browser extension is experimental and is not included.

 Use the new package and its matching signed index together. The desktop uses the operating system WebView and includes the Rust command-line client. Both clients use the pinned sQTP 0.2.0 executable and sqfetch. No Node.js installation is needed.

Choose **SuperDownload** for a desktop. It includes sqget. Expand **sqget** on the download page for a server or a terminal-only installation. Select one format per machine. Keep the extracted files together.

Check your package against the SHA-256 shown on the download page before opening it. Use Get-FileHash on Windows, shasum -a 256 on macOS or sha256sum on Linux. For signed incremental downloads, use the matching .sqi and a trusted publisher certificate as described in the [download guide](GUIDE.md). Verify the publisher independently before trusting a new certificate.

- **Windows x64** — The desktop needs Microsoft Edge WebView2 Runtime. Extract the ZIP and start SuperDownload.exe. In the standalone folder run `.\sqget.exe --version`.
- **macOS** — The desktop uses WKWebView. Select Apple Silicon or Intel. Extract the application ZIP and copy the app to Applications. For terminal use only, choose the sqget DMG or ZIP.
- **Linux x64 / ARM64** — Requires glibc 2.38 or newer. Use apt install ./FILE.deb on Debian or Ubuntu, dnf install ./FILE.rpm on RPM systems or pacman -U ./FILE.pkg.tar.zst on Arch systems. Replace FILE with the downloaded name. Choose the desktop or CLI package, as some packages conflict. For portable use extract tar.gz or run chmod +x on the AppImage before launching it. AppImages may require FUSE. The desktop requires a graphical session and WebKitGTK 4.1 (libwebkit2gtk-4.1-0 on Debian/Ubuntu). The standalone CLI needs no WebView.
- **Android ARM64 (API 26+)** — Install the APK for the mobile interface. The separate terminal archive contains sqget and libsqtp.so. Extract both in a private executable directory such as Termux home, run `chmod +x sqget` and `./sqget --version`. This CLI supports sQTP direct transfers and signed HTTPS download and repair. Read its included instructions for the required peer and size limits.

## Download preview

Paste an official signed package or .sqi link into the desktop editor and choose **Estimate download**. If a local package is suggested, choose **Use this file** to apply it. For the CLI, append --estimate to a signed HTTP download or direct pull. To download afterwards, remove --estimate and pass the suggested path with --reuse. Review the full download checkbox separately.

The HTTP estimate reads signed metadata and scans local data. Downloading reads metadata again. Reported net savings refer to a single transfer. Temporary disk space can be needed. For ordinary signed origins without an authenticated target size, the UI omits net savings. Native, TCP and QUIC compare a local file to the pinned root offline. A differing root requires peer negotiation. Plain URLs, download codes, Android and self-update do not offer this preview.

## 中文安装说明

[桌面版及移动端下载](https://superroute.ca/sqtp?lang=zh#superdownload) · [开放应用中心](https://open.superroute.ca/developer/sqtp?lang=chs#superdownload)

0.2.0 使用系统网页组件和 Rust 版 sqget。Windows 需要 WebView2，macOS 使用 WKWebView，Linux 需要 WebKitGTK 4.1。桌面版内置 sqget。服务器和只用终端的用户可展开独立命令行下载区。每台设备选择一种格式即可。下载后先核对 SHA-256，解压后保留同目录文件。Windows 选择 x64，macOS 按芯片选择版本。Linux 需要 glibc 2.38 或更高版本，命令行工具无需图形环境。Android 应用与命令行工具分开发布，均面向 ARM64。Android 命令行版支持直连及签名 HTTPS 下载与修复，具体参数见包内说明。

桌面端重启后会暂停恢复的队列，已中断的任务需手动重试。带凭据、临时授权等任务不会保存。保留原始安装包可供后续更新复用。签名更新包下载后需手动安装，全量传输默认关闭。首次安装请用浏览器下载。桌面版与 Rust 版 sqget 可识别后续版本的官方安装包链接和 .sqi 链接，先验证签名清单。Android 系统下载不含这项功能。浏览器扩展仍在测试。

### 预估下载量

在桌面任务编辑器粘贴已签名的安装包或 .sqi 链接，点击“预估下载量”。如有旧包，点击“使用此旧文件”应用建议。终端可追加 --estimate，下载时去掉该选项并通过 --reuse 指定旧文件。预估会扫描本地数据、读取元数据，正式下载会再次读取元数据。全量传输仍需单独授权。

Native、TCP 和 QUIC 直连预估仅在本地比对根摘要，部分复用量需连接后协商。普通未签名链接、下载码、Android 和自更新命令尚无此预估功能。
