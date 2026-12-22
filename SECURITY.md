# Security

## Check that a download is genuine

Every Mixtape APK on this page is built by GitHub Actions straight from the source code, signed in that same run and published here automatically. Two things let you check a file yourself.

### 1. The signing key

Every release is signed with the same key. Android only lets an update install over Mixtape if it's signed with that key, so a tampered APK can't replace yours. The certificate's SHA‑256 fingerprint is:

```
9F:6A:D0:1D:6B:AB:18:54:0D:2F:25:9B:D8:9B:A3:C8:05:4A:E1:70:C5:3C:C9:9E:46:12:D7:C8:E6:D0:C6:F8
```

**On a computer** with the Android SDK build tools:

```sh
apksigner verify --print-certs Mixtape-v0.55.apk
```

Look for `Signer #1 certificate SHA-256 digest`. It should match the fingerprint above (the tool prints it without the colons).

**On Android**, an app like AppVerifier (open source) shows the fingerprint of any APK or installed app.

### 2. The checksum

Each release lists the APK's SHA‑256 checksum and attaches it as a `.sha256` file. To compare:

```sh
# macOS / Linux
shasum -a 256 Mixtape-v0.55.apk

# Windows (PowerShell)
Get-FileHash Mixtape-v0.55.apk -Algorithm SHA256
```

### Windows

The Windows installer (`Mixtape-PC-vX.X.X-setup.exe`) is built by GitHub Actions the same way. It isn't code-signed yet, so Windows shows an "unknown publisher" warning: check the checksum instead. Each Windows release lists it and attaches a `.sha256` file:

```powershell
Get-FileHash Mixtape-PC-v0.1.1-setup.exe -Algorithm SHA256
```

The download tools Mixtape for Windows fetches the first time (yt-dlp, ffmpeg, Deno) come only from their official GitHub releases, and Mixtape checks each one against its published SHA-256 checksum before using it.

If either one doesn't match, don't install the file. Download it again from this page, and please tell me.

**Only download Mixtape from [this page](https://github.com/ABpowerMF/Mixtape/releases).** Copies anywhere else aren't official.

## Reporting a security problem

Found something that could put people's phones or data at risk? Please **don't open a public issue**. Instead:

- use **Security → Report a vulnerability** on this repository (it stays private), or
- message the developer directly on [Discord](https://discord.gg/s74fs5SZYZ).

Say what you found and, if you can, how to reproduce it. I'll reply as soon as I can, fix it, and credit you in the release notes if you'd like.
