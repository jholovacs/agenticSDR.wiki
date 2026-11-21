# Downloads

**Latest release: [0.1.18](https://github.com/jholovacs/agenticSDR/releases/tag/v0.1.18)** (commit `ffcb0b38aabc3725de982be67c487c5786391970`)

Installers are built automatically on every merge to `main`. Version scheme: `0.1.<GitHub Actions run number>`.

## Packages

| Platform | File | SHA-256 | Notes |
| --- | --- | --- | --- |
| Debian / Ubuntu | [agenticsdr_0.1.18_amd64.deb](https://github.com/jholovacs/agenticSDR/releases/download/v0.1.18/agenticsdr_0.1.18_amd64.deb) | `b9f4d48c55a645eabfa1462dec1c3965b24537b463a83eac98ffe16363b1d638` | `sudo apt install ./…` — asks for OpenAI endpoint; needs `librtlsdr0` |
| Windows x64 | [AgenticSdr-0.1.18.msi](https://github.com/jholovacs/agenticSDR/releases/download/v0.1.18/AgenticSdr-0.1.18.msi) | `1eb6ba18f66163703a124d5bb4099e58a8cf03734c94ca9f797a920b0e62b25d` | Installs/upgrades the **AgenticSdr** service in place; Start Menu opens the page |
| macOS Apple Silicon | [agenticsdr-0.1.18-osx-arm64.zip](https://github.com/jholovacs/agenticSDR/releases/download/v0.1.18/agenticsdr-0.1.18-osx-arm64.zip) | `a1cfbb88e514a76e9ec4be14675d7544ac4821fb2ad0b7565dfed6e068d23c61` | Unzip, run `./AgenticSdr.Host`; `brew install librtlsdr` |
| macOS Intel | [agenticsdr-0.1.18-osx-x64.zip](https://github.com/jholovacs/agenticSDR/releases/download/v0.1.18/agenticsdr-0.1.18-osx-x64.zip) | `7db2890391ee2c45f2984b3ff5dd3975137f6639120311720d58afa2c6a9eedb` | Unzip, run `./AgenticSdr.Host`; `brew install librtlsdr` |

Full checksum file: [SHA256SUMS.txt](https://github.com/jholovacs/agenticSDR/releases/download/v0.1.18/SHA256SUMS.txt)

Verify after download:

```bash
sha256sum -c SHA256SUMS.txt
# Windows (PowerShell):
# Get-FileHash .\AgenticSdr-0.1.18.msi -Algorithm SHA256
```

## Quick start

1. Download the package for your OS from the table above (or the [release page](https://github.com/jholovacs/agenticSDR/releases/tag/v0.1.18)).
2. Install or unzip it.
3. Open http://127.0.0.1:5088
4. **Start radio** → **Known channels** → **NOAA weather** to confirm audio.

New to SDRs? Read the [beginner’s guide](https://github.com/jholovacs/agenticSDR/blob/main/GUIDE.md) in the repo.

## All releases

[Release list](https://github.com/jholovacs/agenticSDR/releases) — every merge publishes a new `v0.1.N` tag with the same four packages plus `SHA256SUMS.txt`.

## Build from source

See the [README](https://github.com/jholovacs/agenticSDR/blob/main/README.md#build-from-source) if you prefer to compile locally instead of using these installers.
