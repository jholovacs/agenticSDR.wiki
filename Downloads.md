# Downloads

**Latest release: [0.1.20](https://github.com/jholovacs/agenticSDR/releases/tag/v0.1.20)** (commit `ddfff36226501f715fc165e62627a35a836ba3dc`)

Installers are built automatically on every merge to `main`. Version scheme: `0.1.<GitHub Actions run number>`.

## Packages

| Platform | File | SHA-256 | Notes |
| --- | --- | --- | --- |
| Debian / Ubuntu | [agenticsdr_0.1.20_amd64.deb](https://github.com/jholovacs/agenticSDR/releases/download/v0.1.20/agenticsdr_0.1.20_amd64.deb) | `6d29acfbea22229ce6e9a10047012a31714dd4e660f2976af841dfa5f9ff89db` | `sudo apt install ./…` — asks for OpenAI endpoint; needs `librtlsdr0` |
| Windows x64 | [AgenticSdr-0.1.20.msi](https://github.com/jholovacs/agenticSDR/releases/download/v0.1.20/AgenticSdr-0.1.20.msi) | `f077a44a3259da74c048f1c240e3277f9187a69bbf85d7a964055edee567795d` | Installs/upgrades the **AgenticSdr** service in place; Start Menu opens the page |
| macOS Apple Silicon | [agenticsdr-0.1.20-osx-arm64.zip](https://github.com/jholovacs/agenticSDR/releases/download/v0.1.20/agenticsdr-0.1.20-osx-arm64.zip) | `2fe47afba97490dd1c8713655314e01bb1921e3c4a6d3f1207d74e1140e91ddf` | Unzip, run `./AgenticSdr.Host`; `brew install librtlsdr` |
| macOS Intel | [agenticsdr-0.1.20-osx-x64.zip](https://github.com/jholovacs/agenticSDR/releases/download/v0.1.20/agenticsdr-0.1.20-osx-x64.zip) | `08b7a8a875bf1d161fa2ada75901ac8405958e72fa49a664eebc73862dcb1ec9` | Unzip, run `./AgenticSdr.Host`; `brew install librtlsdr` |

Full checksum file: [SHA256SUMS.txt](https://github.com/jholovacs/agenticSDR/releases/download/v0.1.20/SHA256SUMS.txt)

Verify after download:

```bash
sha256sum -c SHA256SUMS.txt
# Windows (PowerShell):
# Get-FileHash .\AgenticSdr-0.1.20.msi -Algorithm SHA256
```

## Quick start

1. Download the package for your OS from the table above (or the [release page](https://github.com/jholovacs/agenticSDR/releases/tag/v0.1.20)).
2. Install or unzip it.
3. Open http://127.0.0.1:5088
4. **Start radio** → **Known channels** → **NOAA weather** to confirm audio.

New to SDRs? Read the [beginner’s guide](https://github.com/jholovacs/agenticSDR/blob/main/GUIDE.md) in the repo.

## All releases

[Release list](https://github.com/jholovacs/agenticSDR/releases) — every merge publishes a new `v0.1.N` tag with the same four packages plus `SHA256SUMS.txt`.

## Build from source

See the [README](https://github.com/jholovacs/agenticSDR/blob/main/README.md#build-from-source) if you prefer to compile locally instead of using these installers.
