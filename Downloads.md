# Downloads

**Latest release: [0.1.7](https://github.com/jholovacs/agenticSDR/releases/tag/v0.1.7)** (commit `79d1388095bbd86d3d8f6e7996d6da8824559f7b`)

Installers are built automatically on every merge to `main`. Version scheme: `0.1.<GitHub Actions run number>`.

## Packages

| Platform | File | SHA-256 | Notes |
| --- | --- | --- | --- |
| Debian / Ubuntu | [agenticsdr_0.1.7_amd64.deb](https://github.com/jholovacs/agenticSDR/releases/download/v0.1.7/agenticsdr_0.1.7_amd64.deb) | `8dfa7c3709f718a0629a47738738258348af1e3d5eb1450ef74464579c9b4589` | `sudo apt install ./…` — asks for OpenAI endpoint; needs `librtlsdr0` |
| Windows x64 | [AgenticSdr-0.1.7.msi](https://github.com/jholovacs/agenticSDR/releases/download/v0.1.7/AgenticSdr-0.1.7.msi) | `779c89c9c99ae496638274f52f65f70f5658fa92fc11c8642060039292318408` | Installs/upgrades the **AgenticSdr** service in place; Start Menu opens the page |
| macOS Apple Silicon | [agenticsdr-0.1.7-osx-arm64.zip](https://github.com/jholovacs/agenticSDR/releases/download/v0.1.7/agenticsdr-0.1.7-osx-arm64.zip) | `105689237c34b130aa40ff6784019f7d1ed4be5a9cf8f6e7a69c21c3b5c4a86b` | Unzip, run `./AgenticSdr.Host`; `brew install librtlsdr` |
| macOS Intel | [agenticsdr-0.1.7-osx-x64.zip](https://github.com/jholovacs/agenticSDR/releases/download/v0.1.7/agenticsdr-0.1.7-osx-x64.zip) | `88bc16f1713719d4ebcc8c8919a1f7a66b06e80a0ff5c942cead77d8fac9010b` | Unzip, run `./AgenticSdr.Host`; `brew install librtlsdr` |

Full checksum file: [SHA256SUMS.txt](https://github.com/jholovacs/agenticSDR/releases/download/v0.1.7/SHA256SUMS.txt)

Verify after download:

```bash
sha256sum -c SHA256SUMS.txt
# Windows (PowerShell):
# Get-FileHash .\AgenticSdr-0.1.7.msi -Algorithm SHA256
```

## Quick start

1. Download the package for your OS from the table above (or the [release page](https://github.com/jholovacs/agenticSDR/releases/tag/v0.1.7)).
2. Install or unzip it.
3. Open http://127.0.0.1:5088
4. **Start radio** → **Known channels** → **NOAA weather** to confirm audio.

New to SDRs? Read the [beginner’s guide](https://github.com/jholovacs/agenticSDR/blob/main/GUIDE.md) in the repo.

## All releases

[Release list](https://github.com/jholovacs/agenticSDR/releases) — every merge publishes a new `v0.1.N` tag with the same four packages plus `SHA256SUMS.txt`.

## Build from source

See the [README](https://github.com/jholovacs/agenticSDR/blob/main/README.md#build-from-source) if you prefer to compile locally instead of using these installers.
