# Belligerently’s Apps and Void Packages

This repository hosts the [app catalog](https://repo.belligerently.dev/) and the [signed XBPS package catalog](https://repo.belligerently.dev/void/).

The XBPS signing key fingerprint is `05:40:c5:3d:10:68:9f:16:b3:11:2a:f7:1e:b4:b2:7f`. The [public key](xbps-signing.pub.pem) is available here.

## Publishing updates

Build and test each package on its target architecture. Give revised builds a new XBPS revision. Use `xbps-rindex -a` to index each new package and `xbps-rindex --privkey /path/to/key.pem --sign-pkg` to sign each binary. Use `xbps-rindex --privkey /path/to/key.pem --sign --signedby Belligerently .` when initializing a new architecture index.

Upload the corresponding source and build recipe as versioned [GitHub Release assets](https://github.com/Belligerently/void-pkgs/releases). Verify the downloads, then commit the binary, signature, architecture index, and updated source links together. GitHub Pages publishes the repository root when `main` changes.
