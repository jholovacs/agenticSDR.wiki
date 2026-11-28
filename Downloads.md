# Downloads

**Latest release: [0.1.23](https://github.com/jholovacs/agenticSDR/releases/tag/v0.1.23)** (commit `c4408edea198ae4075a749c8b4374d7876043ce3`)

Installers are built automatically on every merge to `main`. Version scheme: `0.1.<GitHub Actions run number>`.

## Packages

| Platform | File | SHA-256 | Notes |
| --- | --- | --- | --- |
| Debian / Ubuntu | [agenticsdr_0.1.23_amd64.deb](https://github.com/jholovacs/agenticSDR/releases/download/v0.1.23/agenticsdr_0.1.23_amd64.deb) | `f8f05637f006e48f798f60e324b1808dd1963813182541e897d289709dff9bdb` | `sudo apt install ./…` — asks for OpenAI endpoint; needs `librtlsdr0` |
| Windows x64 | [AgenticSdr-0.1.23.msi](https://github.com/jholovacs/agenticSDR/releases/download/v0.1.23/AgenticSdr-0.1.23.msi) | `7a604f1b456748c5402d6b1bac1856ebbab4d37b1bf797dee56f69eed8b5d973` | Installs/upgrades the **AgenticSdr** service in place; Start Menu opens the page |
| macOS Apple Silicon | [agenticsdr-0.1.23-osx-arm64.zip](https://github.com/jholovacs/agenticSDR/releases/download/v0.1.23/agenticsdr-0.1.23-osx-arm64.zip) | `dc7c554348b8a65d752ef40bae6897f5a48f5d78b80d708ca2f9052f61893999` | Unzip, run `./AgenticSdr.Host`; `brew install librtlsdr` |
| macOS Intel | [agenticsdr-0.1.23-osx-x64.zip](https://github.com/jholovacs/agenticSDR/releases/download/v0.1.23/agenticsdr-0.1.23-osx-x64.zip) | `07476885ba36bc91583fb9bfae9495ffa99d4d31ae547aa9dc4fedc4caea8b59` | Unzip, run `./AgenticSdr.Host`; `brew install librtlsdr` |

Full checksum file: [SHA256SUMS.txt](https://github.com/jholovacs/agenticSDR/releases/download/v0.1.23/SHA256SUMS.txt)

Verify after download:

```bash
sha256sum -c SHA256SUMS.txt
# Windows (PowerShell):
# Get-FileHash .\AgenticSdr-0.1.23.msi -Algorithm SHA256
```

## Quick start

1. Download the package for your OS from the table above (or the [release page](https://github.com/jholovacs/agenticSDR/releases/tag/v0.1.23)).
2. Install or unzip it.
3. Open http://127.0.0.1:5088
4. **Start radio** → **Known channels** → **NOAA weather** to confirm audio.

New to SDRs? Read the [beginner’s guide](https://github.com/jholovacs/agenticSDR/blob/main/GUIDE.md) in the repo.

## All releases

[Release list](https://github.com/jholovacs/agenticSDR/releases) — every merge publishes a new `v0.1.N` tag with the same four packages plus `SHA256SUMS.txt`.

## Build from source

See the [README](https://github.com/jholovacs/agenticSDR/blob/main/README.md#build-from-source) if you prefer to compile locally instead of using these installers.
