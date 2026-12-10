# Downloads

**Latest release: [0.1.25](https://github.com/jholovacs/agenticSDR/releases/tag/v0.1.25)** (commit `0a86c113eea8e0e567bf11324f9cb954f13ba56c`)

Installers are built automatically on every merge to `main`. Version scheme: `0.1.<GitHub Actions run number>`.

## Packages

| Platform | File | SHA-256 | Notes |
| --- | --- | --- | --- |
| Debian / Ubuntu | [agenticsdr_0.1.25_amd64.deb](https://github.com/jholovacs/agenticSDR/releases/download/v0.1.25/agenticsdr_0.1.25_amd64.deb) | `8a9ee93ef081030d7acc60af56a5fbf097a9f6053beac5a8401c1730f5e30361` | `sudo apt install ./…` — asks for OpenAI endpoint; needs `librtlsdr0` |
| Windows x64 | [AgenticSdr-0.1.25.msi](https://github.com/jholovacs/agenticSDR/releases/download/v0.1.25/AgenticSdr-0.1.25.msi) | `fe0ae7c492bbc69b304a60dae9a049805c6dd979d599af508516f630c81f2602` | Installs/upgrades the **AgenticSdr** service in place; Start Menu opens the page |
| macOS Apple Silicon | [agenticsdr-0.1.25-osx-arm64.zip](https://github.com/jholovacs/agenticSDR/releases/download/v0.1.25/agenticsdr-0.1.25-osx-arm64.zip) | `c9710f440bade8c072f7694d22fc28b3e7e39562285d16305753ff86040dfd12` | Unzip, run `./AgenticSdr.Host`; `brew install librtlsdr` |
| macOS Intel | [agenticsdr-0.1.25-osx-x64.zip](https://github.com/jholovacs/agenticSDR/releases/download/v0.1.25/agenticsdr-0.1.25-osx-x64.zip) | `d8b046910e1b3e8f15048994a98be9504925e249d8d3d87855a8c9c2c14d980b` | Unzip, run `./AgenticSdr.Host`; `brew install librtlsdr` |

Full checksum file: [SHA256SUMS.txt](https://github.com/jholovacs/agenticSDR/releases/download/v0.1.25/SHA256SUMS.txt)

Verify after download:

```bash
sha256sum -c SHA256SUMS.txt
# Windows (PowerShell):
# Get-FileHash .\AgenticSdr-0.1.25.msi -Algorithm SHA256
```

## Quick start

1. Download the package for your OS from the table above (or the [release page](https://github.com/jholovacs/agenticSDR/releases/tag/v0.1.25)).
2. Install or unzip it.
3. Open http://127.0.0.1:5088
4. **Start radio** → **Known channels** → **NOAA weather** to confirm audio.

New to SDRs? Read the [beginner’s guide](https://github.com/jholovacs/agenticSDR/blob/main/GUIDE.md) in the repo.

## All releases

[Release list](https://github.com/jholovacs/agenticSDR/releases) — every merge publishes a new `v0.1.N` tag with the same four packages plus `SHA256SUMS.txt`.

## Build from source

See the [README](https://github.com/jholovacs/agenticSDR/blob/main/README.md#build-from-source) if you prefer to compile locally instead of using these installers.
