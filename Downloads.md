# Downloads

**Latest release: [0.1.10](https://github.com/jholovacs/agenticSDR/releases/tag/v0.1.10)** (commit `0dd2daac2913a109b63a65bdbe9a023f181464f2`)

Installers are built automatically on every merge to `main`. Version scheme: `0.1.<GitHub Actions run number>`.

## Packages

| Platform | File | SHA-256 | Notes |
| --- | --- | --- | --- |
| Debian / Ubuntu | [agenticsdr_0.1.10_amd64.deb](https://github.com/jholovacs/agenticSDR/releases/download/v0.1.10/agenticsdr_0.1.10_amd64.deb) | `4aa8f91afa5d0eef36e61ff0e8e6bcce3b5874ee7e42ee78f09c2ad495ea68ae` | `sudo apt install ./…` — asks for OpenAI endpoint; needs `librtlsdr0` |
| Windows x64 | [AgenticSdr-0.1.10.msi](https://github.com/jholovacs/agenticSDR/releases/download/v0.1.10/AgenticSdr-0.1.10.msi) | `ab9b64362c68665757105fba162f1decc7a0cbdf140925476932eecbf6652342` | Installs/upgrades the **AgenticSdr** service in place; Start Menu opens the page |
| macOS Apple Silicon | [agenticsdr-0.1.10-osx-arm64.zip](https://github.com/jholovacs/agenticSDR/releases/download/v0.1.10/agenticsdr-0.1.10-osx-arm64.zip) | `820524dd0b48f3eda11d719fed5d4b5169a7227a4d430eb9250e4525fd53e630` | Unzip, run `./AgenticSdr.Host`; `brew install librtlsdr` |
| macOS Intel | [agenticsdr-0.1.10-osx-x64.zip](https://github.com/jholovacs/agenticSDR/releases/download/v0.1.10/agenticsdr-0.1.10-osx-x64.zip) | `bf8b83211d692099333cde575349744f3cc459c987c97baf37505190fc6b0df6` | Unzip, run `./AgenticSdr.Host`; `brew install librtlsdr` |

Full checksum file: [SHA256SUMS.txt](https://github.com/jholovacs/agenticSDR/releases/download/v0.1.10/SHA256SUMS.txt)

Verify after download:

```bash
sha256sum -c SHA256SUMS.txt
# Windows (PowerShell):
# Get-FileHash .\AgenticSdr-0.1.10.msi -Algorithm SHA256
```

## Quick start

1. Download the package for your OS from the table above (or the [release page](https://github.com/jholovacs/agenticSDR/releases/tag/v0.1.10)).
2. Install or unzip it.
3. Open http://127.0.0.1:5088
4. **Start radio** → **Known channels** → **NOAA weather** to confirm audio.

New to SDRs? Read the [beginner’s guide](https://github.com/jholovacs/agenticSDR/blob/main/GUIDE.md) in the repo.

## All releases

[Release list](https://github.com/jholovacs/agenticSDR/releases) — every merge publishes a new `v0.1.N` tag with the same four packages plus `SHA256SUMS.txt`.

## Build from source

See the [README](https://github.com/jholovacs/agenticSDR/blob/main/README.md#build-from-source) if you prefer to compile locally instead of using these installers.
