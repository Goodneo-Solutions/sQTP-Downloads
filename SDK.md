# sQTP SDK 0.1.1 / 开发者预览版

[Download the SDK · 下载 SDK](https://github.com/Goodneo-Solutions/sQTP-Downloads/releases/tag/sqtp-sdk-v0.1.1)

新增 Node.js 下载码查询。运行 `node examples/describe.mjs /absolute/path/to/sqtp APP-STABLE` 可在下载前核验发布者、文件名、版本、大小和传输方式。请预先配置可信发布者，并替换示例码。查询可能访问解析服务并记录防回滚版本，不会下载文件内容。原生库与 0.1.0 一致。

选择与应用架构匹配的 ZIP。每份 ZIP 都有同名签名索引。请使用独立可信的发布者证书验证，最低版本为 `2026122002`。本预览版用于受控环境的集成测试。

| 应用平台 | 架构 | 接入方式 |
|---|---|---|
| Android | ARM64，API 26 起 | AAR，Java 和 Kotlin 均可调用 |
| iOS | ARM64 设备和模拟器 | XCFramework、Swift 封装 |
| macOS | Apple Silicon、Intel | 动态库、Swift、C、Python、Dart、.NET |
| Linux | x64、ARM64 | 动态库、C、Python、Dart、.NET |
| Windows | x64 | DLL、C、Python、Dart、.NET |
| Node.js 22+ | 与 sQTP CLI 匹配 | 加载 index.mjs，需要另装 sQTP CLI 0.2.0 |
| Web、React、React Native | 链接交接 | HTTPS 下载地址和 sqtp:// 唤起，需安装对应应用 |

原生库提供阻塞式文件接口。请在工作线程执行。用 `init` 创建独立设备身份，私钥只保存在本机。双方通过可信渠道交换公钥证书。服务端用 `publish` 发布指定文件，客户端用 `pull` 拉取。客户端需要从可信渠道获得目标文件的根摘要。多客户端上传使用 Node.js 的 `serve` 和客户端的 `send`。不要把网络请求直接作为 SDK 参数执行。

增量更新时保留本地旧文件。签名 HTTP 下载使用发布者证书、最低可信版本和大小上限，原位修复使用 `repair`。本地没有可复用数据时，需要针对该次签名下载明确授权全量传输。普通网页不会自动获得浏览器原生 UDP 能力。

## Verification and scope

The SDK release contains eight ZIPs. The manifest is sdk-manifest.json.
Use the trusted publisher certificate with the signed manifest and matching
sidecars. The embedded libraries are built from the 0.2.1 core candidate.
The Node adapter uses the separately published 0.2.0 CLI.
The two are independently versioned. Apple notarization and Authenticode
publisher signing are not included.

Direct pull was tested on macOS, Linux and Windows. Android and iOS tests
used ARM64 emulators or simulators. Real devices and production loads are
outside this preview's test coverage. Web, React and React Native provide
links only. Flutter callers must integrate the native library with their
platform build.


# sQTP SDK · 0.1.1 developer preview

For trusted applications. Use only locally configured paths, authorities,
versions and limits. Never pass an incoming JSON object directly to a binding.
Obtain the other device's public certificate and root via a trusted channel.
Keep private keys outside served directories. A full download of signed data
requires per-task approval. There is no automatic protocol fallback.

## Node.js 22+

### Inspect a download code before requesting a file

New in 0.1.1, `await sdk.describe(code, { signal })` verifies the signed
metadata using the locally configured publisher and trust profile. It may
contact a resolver and update local rollback records. It does not download
the file or grant permission for a full transfer.

    node examples/describe.mjs /absolute/path/to/sqtp APP-STABLE

Replace APP-STABLE with a trusted code. The result includes name, size in
bytes, version, root, publisher, expires, engine and the native, tcp, quic
and http availability flags. Treat the name as a display hint. Choose a
safe local output path separately. Use a fresh lookup when the code changes.
An alias may point to a newer version by the time receive runs.

Invalid codes, unknown publishers and unsupported numeric ranges reject
the promise. A cancelled lookup also rejects. Keep credentials, codes
and resolver details out of logs. This addition is specific to Node.js.
Native libraries and the browser handoff API are unchanged.

### Running transfers

The Node adapter needs the sQTP CLI 0.2.0 on the same host. Use an absolute
path and import createSqtp from index.mjs. It spawns one process per operation
and accepts an AbortSignal. No shell, SDK daemon or sqget install is required.
See examples/publish.mjs and examples/pull.mjs. For a long-running receiver
use serve with address, identity, slots, max, capacity and transport (all,
native, tcp or quic). Provision each slots/NAME directory with peer.der, policy
containing sync and an existing data file. A sender calls send with engine,
address, identity, peer and file. Signed HTTP receive accepts mode update
or repair, source, peer, minVersion, output, max, reuse, index, root and
allowFull. Use mode code only with a provisioned sQTP trust profile.

## Embedded file API

Load the package's native library from a trusted location. Use sqtp.h from C
or C++. The sqtp_file_v1 call accepts UTF-8 JSON bytes (up to 65536) and their
length. Return values are 0 success, 1 operation error, 2 invalid buffer and
3 caught panic. One security preset per process. Operations block and must run
on a worker thread. The caller owns paths and buffers. Write access is needed
in the destination's parent directory. A direct pull needs an existing regular
destination. Keep a backup when testing updates.

    {"op":"init","args":["client"]}
    {"op":"publish","args":["native","127.0.0.1:8705","server","client/cert.der","map.bin"]}
    {"op":"pull","args":["native","127.0.0.1:8705","client","server/cert.der","10485760","ROOT","local.bin","--reuse=old.bin"],"allow_full":false}
    {"op":"sync-send","args":["tcp","127.0.0.1:8704","client","server/cert.der","map.bin"]}
    {"op":"index","args":["map.bin","--identity=server","--version=5","--hierarchical"]}
    {"op":"download","args":["https://example.org/map.bin","--peer=server.der","--min-version=5","--max=10485760","--output=map.bin","--reuse=old.bin"]}

Replace ROOT with the 64-digit delta root. Use matching native, tcp or quic
on both peers. The publisher serves one connection. For a new direct pull
or signed download without reusable data pass allow_full true only after
consent. Set ultra true on all calls for an Ultra process. repair requires an
existing file. Use a dedicated writable directory for sQTP state.

* Android ARM64 API 26+ uses the AAR and ca.superroute.sqtp.Sqtp.run(op, ultra, allowFull, args...).
* Apple ARM64 uses SQTP.swift and the linked native library. Link the device or simulator archive for iOS.
* .NET uses Sqtp.cs with the native library in the application's private library search path.
* Python uses Sqtp(absolute_library_path).run(op, *args). Dart uses transfer(library, op, args) from an isolate.
* Web and React build public HTTPS and sqtp:// links. React Native's openDownload requests an installed handler. These helpers do not implement a browser transport. Only send public URLs through a deep link. Installation of the handler and a confirmation may be required.

Preview limitations include no embedded job cancellation, no browser UDP, and
no compatibility guarantee for the JSON API. Do not use this preview as an
untrusted network service. Use the included third-party notices when redistributing.
