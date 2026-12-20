# SuperDownload 0.1.7 · Native desktop rebuild (R2) · Developer preview

[Choose a platform](https://superroute.ca/sqtp?lang=en#superdownload) · [Release assets](https://github.com/Goodneo-Solutions/sQTP-Downloads/releases/tag/superdownload-v0.1.7) · [Test coverage](https://github.com/Goodneo-Solutions/sQTP-Downloads/releases/download/superdownload-v0.1.7/TEST-RESULTS.md)

R2 keeps version 0.1.7. Use the new package and its matching signed index together. The desktop uses the operating system WebView and includes the Rust command-line client. Both clients use the pinned sQTP 0.2.0 executable and sqfetch. No Node.js installation is needed.

Choose **SuperDownload** for a desktop. It includes sqget. Expand **sqget** on the download page for a server or a terminal-only installation. Select one format per machine. Keep the extracted files together.

Check your package against the SHA-256 shown on the download page before opening it. Use Get-FileHash on Windows, shasum -a 256 on macOS or sha256sum on Linux. For signed incremental downloads, use the matching .sqi and a trusted publisher certificate as described in the [download guide](GUIDE.md). Verify the publisher independently before trusting a new certificate.

- **Windows x64** — The desktop needs Microsoft Edge WebView2 Runtime. Extract the ZIP and start SuperDownload.exe. In the standalone folder run `.\sqget.exe --version`.
- **macOS** — The desktop uses WKWebView. Select Apple Silicon or Intel. Extract the application ZIP and copy the app to Applications. For terminal use only, choose the sqget DMG or ZIP.
- **Linux x64 / ARM64** — Requires glibc 2.38 or newer. Use apt install ./FILE.deb on Debian or Ubuntu, dnf install ./FILE.rpm on RPM systems or pacman -U ./FILE.pkg.tar.zst on Arch systems. Replace FILE with the downloaded name. Choose the desktop or CLI package, as some packages conflict. For portable use extract tar.gz or run chmod +x on the AppImage before launching it. AppImages may require FUSE. The desktop requires a graphical session and WebKitGTK 4.1 (libwebkit2gtk-4.1-0 on Debian/Ubuntu). The standalone CLI needs no WebView.
- **Android ARM64 (API 26+)** — Install the APK for the mobile interface. The separate terminal archive contains sqget and libsqtp.so. Extract both in a private executable directory such as Termux home, run `chmod +x sqget` and `./sqget --version`. This CLI supports sQTP direct transfers and signed HTTPS download and repair. Read its included instructions for the required peer and size limits.

## 中文安装说明

[桌面版及移动端下载](https://superroute.ca/sqtp?lang=zh#superdownload) · [开放应用中心](https://open.superroute.ca/developer/sqtp?lang=chs#superdownload)

0.1.7 R2 使用系统网页组件和 Rust 版 sqget。Windows 需要 WebView2，macOS 使用 WKWebView，Linux 需要 WebKitGTK 4.1。桌面版内置 sqget。服务器和只用终端的用户可展开独立命令行下载区。每台设备选择一种格式即可。下载后先核对 SHA-256，解压后保留同目录文件。Windows 选择 x64，macOS 按芯片选择版本。Linux 需要 glibc 2.38 或更高版本，命令行工具无需图形环境。Android 应用与命令行工具分开发布，均面向 ARM64。Android 命令行版支持直连及签名 HTTPS 下载与修复，具体参数见包内说明。
