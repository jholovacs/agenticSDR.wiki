# Downloads

**Latest release: [0.1.24](https://github.com/jholovacs/agenticSDR/releases/tag/v0.1.24)** (commit `cd4c2379e803f904a95329d398e722bda1453835`)

Installers are built automatically on every merge to `main`. Version scheme: `0.1.<GitHub Actions run number>`.

## Packages

| Platform | File | SHA-256 | Notes |
| --- | --- | --- | --- |
| Debian / Ubuntu | [agenticsdr_0.1.24_amd64.deb](https://github.com/jholovacs/agenticSDR/releases/download/v0.1.24/agenticsdr_0.1.24_amd64.deb) | `b4b6dc2381650b43dd917132506f7f9df0deb500bad68668fe0a5c04b21275cb` | `sudo apt install ./…` — asks for OpenAI endpoint; needs `librtlsdr0` |
| Windows x64 | [AgenticSdr-0.1.24.msi](https://github.com/jholovacs/agenticSDR/releases/download/v0.1.24/AgenticSdr-0.1.24.msi) | `93beae16bce55eb6b1e426397c2d007fb1c773e035a98e39c28a624ac9e259c5` | Installs/upgrades the **AgenticSdr** service in place; Start Menu opens the page |
| macOS Apple Silicon | [agenticsdr-0.1.24-osx-arm64.zip](https://github.com/jholovacs/agenticSDR/releases/download/v0.1.24/agenticsdr-0.1.24-osx-arm64.zip) | `d4e5cfdce7e062885e28e3ac8466a6755a1fb77ba775a627c4e26fb4d672d229` | Unzip, run `./AgenticSdr.Host`; `brew install librtlsdr` |
| macOS Intel | [agenticsdr-0.1.24-osx-x64.zip](https://github.com/jholovacs/agenticSDR/releases/download/v0.1.24/agenticsdr-0.1.24-osx-x64.zip) | `90ba62cf3904db2f1b82e5c307b677b865559d1fd3908705206bc0df894f9071` | Unzip, run `./AgenticSdr.Host`; `brew install librtlsdr` |

Full checksum file: [SHA256SUMS.txt](https://github.com/jholovacs/agenticSDR/releases/download/v0.1.24/SHA256SUMS.txt)

Verify after download:

```bash
sha256sum -c SHA256SUMS.txt
# Windows (PowerShell):
# Get-FileHash .\AgenticSdr-0.1.24.msi -Algorithm SHA256
```

## Quick start

1. Download the package for your OS from the table above (or the [release page](https://github.com/jholovacs/agenticSDR/releases/tag/v0.1.24)).
2. Install or unzip it.
3. Open http://127.0.0.1:5088
4. **Start radio** → **Known channels** → **NOAA weather** to confirm audio.

New to SDRs? Read the [beginner’s guide](https://github.com/jholovacs/agenticSDR/blob/main/GUIDE.md) in the repo.

## All releases

[Release list](https://github.com/jholovacs/agenticSDR/releases) — every merge publishes a new `v0.1.N` tag with the same four packages plus `SHA256SUMS.txt`.

## Build from source

See the [README](https://github.com/jholovacs/agenticSDR/blob/main/README.md#build-from-source) if you prefer to compile locally instead of using these installers.
