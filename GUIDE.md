# sQTP CLI 0.2.6

Developer preview for controlled networks. Use the ZIP for your operating
system and processor. These are command-line programs. Run them in a
terminal. Windows builds use the Microsoft Visual C++ x64 runtime.
No Apple notarization or Windows Authenticode signature is claimed.

## Check your local configuration

Extract the ZIP after verifying the download. On Unix, make the program
executable if your extractor did not preserve permissions.

```sh
chmod +x ./sqtp
./sqtp security
./sqtp --security=ultra security
```

In Windows PowerShell run `.\sqtp.exe security`. No connection is needed.

## Try an authenticated transfer on one computer

Use a new private working directory. Run the following commands there
with the program available on PATH. Keep both key.der files private.
On separate machines, exchange and verify the peer certificates using
a trusted channel before connecting.

```sh
sqtp init sender
sqtp init receiver
```

Put a small test file named original.bin in the working directory.
In one terminal start the receiver with a 10 MiB limit.

```sh
sqtp n-listen 127.0.0.1:8704 receiver sender/cert.der 10485760 received.bin
```

In another terminal, in the same working directory, send the file.

```sh
sqtp n-send 127.0.0.1:8704 sender receiver/cert.der original.bin
```

Compare the files before proceeding. Use `cmp original.bin received.bin`
on macOS or Linux, or `Get-FileHash original.bin,received.bin` in PowerShell.
Do not expose the listener to an untrusted network.

## Update an existing file

Use `sqtp delta-root NEW_FILE` to get its target content root. Authenticate
this root independently. Publish on the source computer and pull into
an existing writable regular file on the destination. For this local
example, use the file received above as the base and replace ROOT with
the verified target root.

```sh
sqtp publish native 127.0.0.1:8704 sender receiver/cert.der NEW_FILE
```

```sh
sqtp pull native 127.0.0.1:8704 receiver sender/cert.der 10485760 ROOT received.bin
```

Use the same transport at both ends. Native uses UDP. TCP and QUIC are
also available by specifying tcp or quic. Keep a backup before updating
valuable files. A first download without a reusable base may need the
entire file.

## Update a large archive whose contents moved

With `--content` both computers cut the file into pieces where its bytes say
so and find a piece wherever it is in the old file. Use it for large
archives that are written anew with most of their contents unchanged. Give
it on both sides. Both need 0.2.1 or later. Native, TCP and QUIC support it.

```sh
sqtp n-sync 127.0.0.1:8704 receiver sender/cert.der 10737418240 archive.bin --content
```

```sh
sqtp sync-send native 127.0.0.1:8704 sender receiver/cert.der --content NEW_ARCHIVE
```

Both files are read whole, and the destination needs room for a second
copy. An interrupted transfer starts again. Without the option a file is
compared in blocks of a fixed size, which suits changes in place.

## Command-line downloader and repair

The same sqtp executable includes both commands. In this example the
origin serves the file and its signed .sqi sidecar with HTTP byte ranges.
Replace the sample URL and use the verified publisher certificate and
minimum version for the actual file.

```sh
sqtp download https://example.org/map.bin --output=map.bin --peer=publisher.der --max=1073741824 --min-version=20 --reuse=old.bin
sqtp repair https://example.org/map.bin --output=map.bin --peer=publisher.der --max=1073741824 --min-version=20
```

Full downloads require explicit consent. GitHub release links redirect,
so use your browser to fetch these ZIPs and .sqi files. This preview
refuses redirects in the HTTP delta engine. It does not make GitHub an
incremental origin.

## Multi-device receiver

The command-line server is included. The following Unix example binds
only to loopback. Start in an empty private directory, with sqtp on PATH.

```sh
umask 077
sqtp init service
sqtp init client
mkdir -p slots/client
cp client/cert.der slots/client/peer.der
printf 'sync\n' > slots/client/policy
touch slots/client/data
sqtp serve 127.0.0.1:8704 service slots 1073741824 --capacity=32 --cache-bytes=67108864
```

From another terminal in the same directory, send a small test file.

```sh
printf 'sample\n' > source
sqtp n-sync-send 127.0.0.1:8704 client service/cert.der source
cmp source slots/client/data
```
