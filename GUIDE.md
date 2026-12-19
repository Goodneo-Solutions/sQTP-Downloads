# sQTP CLI 0.2.0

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
