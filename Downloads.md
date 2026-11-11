# Downloads

**Latest release: [0.1.6](https://github.com/jholovacs/agenticSDR/releases/tag/v0.1.6)** (commit `c56bf00a9bcc77aafa8e60809d3ce2a0f1837555`)

Installers are built automatically on every merge to `main`. Version scheme: `0.1.<GitHub Actions run number>`.

## Packages

| Platform | File | SHA-256 | Notes |
| --- | --- | --- | --- |
| Debian / Ubuntu | [agenticsdr_0.1.6_amd64.deb](https://github.com/jholovacs/agenticSDR/releases/download/v0.1.6/agenticsdr_0.1.6_amd64.deb) | `ab1e6ff3557ab13402ec059558659ff7ea497d5c544083596312c47d1661b4f8` | `sudo apt install ./…` — asks for OpenAI endpoint; needs `librtlsdr0` |
| Windows x64 | [AgenticSdr-0.1.6.msi](https://github.com/jholovacs/agenticSDR/releases/download/v0.1.6/AgenticSdr-0.1.6.msi) | `1ea2184542ba9213167859a65eef266ceb1f23222f7050543ee56c14406ae2da` | Installs/upgrades the **AgenticSdr** service in place; Start Menu opens the page |
| macOS Apple Silicon | [agenticsdr-0.1.6-osx-arm64.zip](https://github.com/jholovacs/agenticSDR/releases/download/v0.1.6/agenticsdr-0.1.6-osx-arm64.zip) | `b3c338fbf49bddfc8c04c2bb41deecd72b72a103f71ad4aed64171b24c74cac1` | Unzip, run `./AgenticSdr.Host`; `brew install librtlsdr` |
| macOS Intel | [agenticsdr-0.1.6-osx-x64.zip](https://github.com/jholovacs/agenticSDR/releases/download/v0.1.6/agenticsdr-0.1.6-osx-x64.zip) | `36ff8640cd8ba640e884b2e7b239b517bb3dd0f002f759426f1b15e2c1e53760` | Unzip, run `./AgenticSdr.Host`; `brew install librtlsdr` |

Full checksum file: [SHA256SUMS.txt](https://github.com/jholovacs/agenticSDR/releases/download/v0.1.6/SHA256SUMS.txt)

Verify after download:

```bash
sha256sum -c SHA256SUMS.txt
# Windows (PowerShell):
# Get-FileHash .\AgenticSdr-0.1.6.msi -Algorithm SHA256
```

## Quick start

1. Download the package for your OS from the table above (or the [release page](https://github.com/jholovacs/agenticSDR/releases/tag/v0.1.6)).
2. Install or unzip it.
3. Open http://127.0.0.1:5088
4. **Start radio** → **Known channels** → **NOAA weather** to confirm audio.

New to SDRs? Read the [beginner’s guide](https://github.com/jholovacs/agenticSDR/blob/main/GUIDE.md) in the repo.

## All releases

[Release list](https://github.com/jholovacs/agenticSDR/releases) — every merge publishes a new `v0.1.N` tag with the same four packages plus `SHA256SUMS.txt`.

## Build from source

See the [README](https://github.com/jholovacs/agenticSDR/blob/main/README.md#build-from-source) if you prefer to compile locally instead of using these installers.
