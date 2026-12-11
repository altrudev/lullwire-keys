# Lullwire release key

Lullwire downloads on https://lullwire.com/download come with `SHA256SUMS.txt` and its signature `SHA256SUMS.txt.sig`. This repository keeps the public key on a second site, so a tampered download server can't swap the key along with the files.

- Key: Ed25519, `release@lullwire.com`
- Fingerprint: `SHA256:JaEXd2+yYpwLVjYDdG4ZGJkXNVGtDro9lW4SvjZ+nTQ`
- File: [`allowed_signers`](allowed_signers)

## Check a download

You need `ssh-keygen`, which comes with Linux, macOS and Windows 10/11 (OpenSSH). Put your download, `SHA256SUMS.txt`, `SHA256SUMS.txt.sig` and `allowed_signers` from this repository in one folder, then run:

```
ssh-keygen -Y verify -f allowed_signers -I release@lullwire.com -n file -s SHA256SUMS.txt.sig < SHA256SUMS.txt
```

It must print `Good "file" signature for release@lullwire.com`. Then check your file against the list:

- Linux: `sha256sum -c SHA256SUMS.txt --ignore-missing`
- macOS: `shasum -a 256 -c SHA256SUMS.txt --ignore-missing`
- Windows (PowerShell): `Get-FileHash .\Lullwire-windows-amd64.zip`, and compare with its line in `SHA256SUMS.txt`

If the key ever changes, the new key will be announced here, signed by this one.
