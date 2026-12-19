# sQTP Indexer 0.1.0

Publisher CLI preview for controlled environments. Choose the archive for
your processor. Extract it, then use `./sqi` on macOS or Linux, or
`.\sqi.exe` in Windows PowerShell. On Unix run `chmod +x ./sqi` if needed.
The examples assume sqi is on PATH.

## Publish a file

Create an identity once in a private location outside the web directory.
Use a test folder named downloads with an existing file named app.zip.

```sh
sqi init
sqi create downloads/app.zip --version=101
sqi info downloads/app.zip.sqi --min-version=101
sqi verify downloads/app.zip --min-version=101
```

The default identity directory is .sqtp/publisher in your home directory.
Set SQI_IDENTITY to choose a different location. Securely back up key.der
and never distribute it. Share only cert.der through a trusted channel.
Use the same security preset for each operation. The default standard
preset uses ML-DSA-65. Use `sqi --security=ultra` before the command for
an ML-DSA-87 identity.

## Update and monitor

```sh
sqi compare archive/old.zip downloads/app.zip
sqi create downloads/app.zip --update --version=102 --json
sqi watch downloads --jobs=4 --interval=10 --audit=3600 --json
```

The signed sidecar stores reusable boundaries. A changed file is still
read in full. Compare estimates reuse before network overhead. An
existing sidecar must pass verification before replacement. Publish
only completed files and use atomic moves into trusted directories.

## Verify a release download

Keep the ZIP and its matching .sqi sidecar together under their original
names. Obtain publisher.der independently and check its fingerprint.
Use the actual file name and signed sequence number from the manifest.

```sh
sqi verify FILE.zip --peer=publisher.der --min-version=SEQUENCE
```

A signed index is separate from operating system application signing.
This preview does not claim Apple notarization or Windows Authenticode
signing.
