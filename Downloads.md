# Downloads

**Latest release: [0.1.9](https://github.com/jholovacs/agenticSDR/releases/tag/v0.1.9)** (commit `c611f59b59a0b859c30fda1455447eed35cabe43`)

Installers are built automatically on every merge to `main`. Version scheme: `0.1.<GitHub Actions run number>`.

## Packages

| Platform | File | SHA-256 | Notes |
| --- | --- | --- | --- |
| Debian / Ubuntu | [agenticsdr_0.1.9_amd64.deb](https://github.com/jholovacs/agenticSDR/releases/download/v0.1.9/agenticsdr_0.1.9_amd64.deb) | `b6a775aa2910eea66bf2fd75beece9fbe113b3e2760cf81d8c906d0c6b11ee0a` | `sudo apt install ./…` — asks for OpenAI endpoint; needs `librtlsdr0` |
| Windows x64 | [AgenticSdr-0.1.9.msi](https://github.com/jholovacs/agenticSDR/releases/download/v0.1.9/AgenticSdr-0.1.9.msi) | `3566d4a7d1cd8dee1e2a0d12c5316ed221d341fbb5d0dafccfd16e058db04754` | Installs/upgrades the **AgenticSdr** service in place; Start Menu opens the page |
| macOS Apple Silicon | [agenticsdr-0.1.9-osx-arm64.zip](https://github.com/jholovacs/agenticSDR/releases/download/v0.1.9/agenticsdr-0.1.9-osx-arm64.zip) | `a410bc1bf33f0af51db0b8e4a0f5d671b7c89cdb58f22349a8bf570b0ed89736` | Unzip, run `./AgenticSdr.Host`; `brew install librtlsdr` |
| macOS Intel | [agenticsdr-0.1.9-osx-x64.zip](https://github.com/jholovacs/agenticSDR/releases/download/v0.1.9/agenticsdr-0.1.9-osx-x64.zip) | `0d0e8fdda7da747d3326e8ce2efbd7601a9431f14581b2df7bbd562e8ce14342` | Unzip, run `./AgenticSdr.Host`; `brew install librtlsdr` |

Full checksum file: [SHA256SUMS.txt](https://github.com/jholovacs/agenticSDR/releases/download/v0.1.9/SHA256SUMS.txt)

Verify after download:

```bash
sha256sum -c SHA256SUMS.txt
# Windows (PowerShell):
# Get-FileHash .\AgenticSdr-0.1.9.msi -Algorithm SHA256
```

## Quick start

1. Download the package for your OS from the table above (or the [release page](https://github.com/jholovacs/agenticSDR/releases/tag/v0.1.9)).
2. Install or unzip it.
3. Open http://127.0.0.1:5088
4. **Start radio** → **Known channels** → **NOAA weather** to confirm audio.

New to SDRs? Read the [beginner’s guide](https://github.com/jholovacs/agenticSDR/blob/main/GUIDE.md) in the repo.

## All releases

[Release list](https://github.com/jholovacs/agenticSDR/releases) — every merge publishes a new `v0.1.N` tag with the same four packages plus `SHA256SUMS.txt`.

## Build from source

See the [README](https://github.com/jholovacs/agenticSDR/blob/main/README.md#build-from-source) if you prefer to compile locally instead of using these installers.
