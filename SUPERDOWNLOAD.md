# SuperDownload 0.2.6 · Desktop and CLI · Developer preview

[Choose a platform](https://superroute.ca/sqtp?lang=en#superdownload) · See TEST-RESULTS.md in the same release.

## New in 0.2.6 / 0.2.6 更新

* Includes sQTP 0.2.6. On Windows a finished download is put in place again for up to five seconds when another program, such as a virus scanner, holds the file. Before, this ended with "Access is denied".
* A Native transfer no longer fails when the other computer stands still for several seconds. It ends after 30 seconds without progress.
* Links to sQTP 0.2.6 and Indexer 0.1.5 are recognized.
* Commands, settings and saved queues are unchanged.

* 内置 sQTP 0.2.6。在 Windows 上，如果杀毒软件等程序暂时占用文件，下载完成后会在五秒内重试，不再报“拒绝访问”。
* 对方电脑停顿几秒时，Native 传输不再失败，连续 30 秒没有进展才结束。
* 可识别 sQTP 0.2.6 和 Indexer 0.1.5 的官方链接。
* 命令、设置和已保存的队列不变。

The desktop restores eligible unfinished jobs on hold. Use Retry for interrupted tasks. Jobs containing credentials, special permissions or unsupported options may be excluded. Preserve the original archive to reuse content in future signed updates. Updates are saved for manual installation.

The desktop CLI supports sqget check-release VERSION and sqget self-update VERSION --reuse ORIGINAL_ARCHIVE -o NEW_ARCHIVE for newer matching packages. The signed manifest is fetched separately. A full package transfer requires explicit permission. The verified index cache has a soft 512 MiB limit. Use sqget cache list --json and sqget cache trim BYTES --yes to inspect and trim it.

Use your browser to download the 0.2.6 packages from GitHub. The desktop and Rust CLI also recognize official SuperDownload package and .sqi links for new releases. They verify the signed manifest before downloading package data. Android system downloads do not use this feature. The desktop includes an experimental Chromium extension.

Use the new package and its matching signed index together. The desktop uses the operating system WebView and includes the Rust command-line client. Both clients use the pinned sQTP 0.2.6 executable and sqfetch. No Node.js installation is needed.

Choose **SuperDownload** for a desktop. It includes sqget. Expand **sqget** on the download page for a server or a terminal-only installation. Select one format per machine. Keep the extracted files together.

Check your package against the SHA-256 shown on the download page before opening it. Use Get-FileHash on Windows, shasum -a 256 on macOS or sha256sum on Linux. For signed incremental downloads, use the matching .sqi and a trusted publisher certificate as described in the included README. Verify the publisher independently before trusting a new certificate.

- **Windows x64** — The desktop needs Microsoft Edge WebView2 Runtime. Extract the ZIP and start SuperDownload.exe. In the standalone folder run `.\sqget.exe --version`.
- **macOS** — The desktop uses WKWebView. Select Apple Silicon or Intel. Extract the application ZIP and copy the app to Applications. For terminal use only, choose the sqget DMG or ZIP.
- **Linux x64 / ARM64** — Requires glibc 2.38 or newer. Use apt install ./FILE.deb on Debian or Ubuntu, dnf install ./FILE.rpm on RPM systems or pacman -U ./FILE.pkg.tar.zst on Arch systems. Replace FILE with the downloaded name. Choose the desktop or CLI package, as some packages conflict. For portable use extract tar.gz or run chmod +x on the AppImage before launching it. AppImages may require FUSE. The desktop requires a graphical session and WebKitGTK 4.1 (libwebkit2gtk-4.1-0 on Debian/Ubuntu). The standalone CLI needs no WebView.
- **Android ARM64 (API 26+)** — Install the APK for the mobile interface. The separate terminal archive contains sqget and libsqtp.so. Extract both in a private executable directory such as Termux home, run `chmod +x sqget` and `./sqget --version`. This CLI supports sQTP direct transfers and signed HTTPS download and repair. Read its included instructions for the required peer and size limits.

## Download preview

Paste an official signed package or .sqi link into the desktop editor and choose **Estimate download**. If a local package is suggested, choose **Use this file** to apply it. For the CLI, append --estimate to a signed HTTP download or direct pull. To download afterwards, remove --estimate and pass the suggested path with --reuse. Review the full download checkbox separately.

An estimate reads signed metadata and scans local data. For official packages, a short-lived cache may avoid repeated response bodies after server revalidation. Signatures are checked again. Clear both index and temporary metadata with sqget cache clear all --yes. Self-update also accepts --estimate. On Android use the signed HTTP preview with a trusted publisher. Native, TCP and QUIC compare local content against the pinned root offline. Partial reuse requires a connection.

## Choosing sources

* Select trusted folders with --reuse-dir or add files with --donor. Search is nonrecursive. Preserve original archives. A matching name alone never establishes integrity.
* Use --route to list direct alternatives for one peer. A new peer starts on the primary transport. A recent successful full transfer can inform future choices. A session uses one peer and one transport.
* For signed HTTP outside the GitHub adapter, add --mirror followed by a same-scheme file URL. Use matching files and validators. To permit a full transfer on cost grounds, specify both --prefer-fastest and --allow-full-download.
* After registering sqtp://, load the desktop resources/extension folder as an unpacked Chromium extension (Contents/Resources/extension on macOS). On another HTTPS site, use the extension button to recognize same-origin .sqi links or matching data-sqtp-index attributes. Confirm in the desktop dialog or Shift-click to keep the browser behavior.

## 中文安装说明

[桌面版及移动端下载](https://superroute.ca/sqtp?lang=zh#superdownload) · [开放应用中心](https://open.superroute.ca/developer/sqtp?lang=chs#superdownload)

0.2.6 使用系统网页组件和 Rust 版 sqget。Windows 需要 WebView2，macOS 使用 WKWebView，Linux 需要 WebKitGTK 4.1。桌面版内置 sqget。服务器和只用终端的用户可展开独立命令行下载区。每台设备选择一种格式即可。下载后先核对 SHA-256，解压后保留同目录文件。Windows 选择 x64，macOS 按芯片选择版本。Linux 需要 glibc 2.38 或更高版本，命令行工具无需图形环境。Android 应用与命令行工具分开发布，均面向 ARM64。Android 命令行版支持直连及签名 HTTPS 下载与修复，具体参数见包内说明。

桌面端重启后会暂停恢复的队列，已中断的任务需手动重试。带凭据、临时授权等任务不会保存。保留原始安装包可供后续更新复用。签名更新包下载后需手动安装，全量传输默认关闭。首次安装请用浏览器下载。桌面版与 Rust 版 sqget 可识别后续版本的官方安装包链接和 .sqi 链接，先验证签名清单。Android 系统下载不含这项功能。浏览器扩展仍在测试。

### 预估下载量

在桌面任务编辑器粘贴已签名的安装包或 .sqi 链接，点击“预估下载量”。如有旧包，点击“使用此旧文件”应用建议。终端可追加 --estimate，下载时去掉该选项并通过 --reuse 指定旧文件。预估会读取元数据并扫描本地文件。官方包的短期缓存通过服务器重新确认后可以节省重复下载，仍会重新验签。自更新也支持 --estimate。Android 签名 HTTP 预估需要可信发布者证书。Native、TCP 和 QUIC 先在本地比对根摘要，部分复用量要等连接后协商。全量下载需要明确授权。

### 来源选择与浏览器

可通过 --reuse-dir 指定最多八个目录，通过 --donor 指定其他旧文件。只搜索目录当前层，复用数据需校验。使用 --route 列出同一发布者的备选直连地址。首次使用主地址，之后可参考最近一小时的有效测速，每次只建立一条直连。常规签名 HTTP 可通过 --mirror 增加同协议镜像，文件和验证标识应保持一致。按成本选择全量需要同时启用 --prefer-fastest 和 --allow-full-download。

注册 sqtp:// 后，在 Chromium 中加载桌面包内的 resources/extension 目录（macOS 为 Contents/Resources/extension）。在其他 HTTPS 页面点击扩展按钮，可识别同源 .sqi 或匹配的 data-sqtp-index 链接。打开后仍需确认，按住 Shift 点击可继续使用浏览器下载。
## Tray / 系统托盘

Close the desktop window to continue transfers when the tray is available. Choose Show to restore the window or Quit to exit. Exiting with pending work requires confirmation. On Linux use a desktop with an AppIndicator host. Without an available tray, closing follows the normal exit flow. The CLI and Android app do not use a desktop tray.

桌面版有托盘时，关闭窗口后继续下载。使用菜单栏或托盘菜单打开窗口、退出程序。有未完成任务时退出需确认。Linux 需要支持 AppIndicator 的桌面。独立命令行版与 Android 不使用桌面托盘。

## Parallel transfer

Use sqget split FILE 2 -o PARTS on the publisher. Serve each part from a separate authenticated endpoint. Use sqget stripe native PARTS/plan.json ADDRESS1 ADDRESS2 --identity RX --peer TX_CERT --root TRUSTED_ROOT --max BYTES -o OUTPUT on the desktop CLI. The same workflow supports tcp and quic. Pin the publisher and the root independently. Full HTTP fallback requires explicit permission.

发布端先用 sqget split 分片，在不同端点提供分片。接收端用 sqget stripe 并行下载，支持 Native、TCP 和 QUIC。请独立核对发布者身份及根摘要。全量 HTTP 回退需要明确授权。
