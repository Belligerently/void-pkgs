# Void packages by Belligerently

This repository publishes signed XBPS packages for Void Linux. See the [package index and installation instructions](https://belligerently.github.io/void-pkgs/).

The XBPS signing key fingerprint is `05:40:c5:3d:10:68:9f:16:b3:11:2a:f7:1e:b4:b2:7f`. The [public key](xbps-signing.pub.pem) is available here.

## Publishing updates

Build and test each package on its target architecture. Give revised builds a new XBPS revision. Use `xbps-rindex -a` to index each new package and `xbps-rindex --privkey /path/to/key.pem --sign-pkg` to sign each binary. Use `xbps-rindex --privkey /path/to/key.pem --sign --signedby Belligerently .` when initializing a new architecture index. Commit the binary, signature, index, and corresponding source together. GitHub Pages publishes the repository root when `main` changes.
