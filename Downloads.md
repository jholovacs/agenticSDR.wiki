# Downloads

**Latest release: [0.1.26](https://github.com/jholovacs/agenticSDR/releases/tag/v0.1.26)** (commit `19ffed9bb61ab4fcf37444e5f1dbf436bca39f07`)

Installers are built automatically on every merge to `main`. Version scheme: `0.1.<GitHub Actions run number>`.

## Packages

| Platform | File | SHA-256 | Notes |
| --- | --- | --- | --- |
| Debian / Ubuntu | [agenticsdr_0.1.26_amd64.deb](https://github.com/jholovacs/agenticSDR/releases/download/v0.1.26/agenticsdr_0.1.26_amd64.deb) | `3f10c5525c1f55d76255e5ecc905613ac75c0345f8e8495763cf2af5783b1d5d` | `sudo apt install ./…` — asks for OpenAI endpoint; needs `librtlsdr0` |
| Windows x64 | [AgenticSdr-0.1.26.msi](https://github.com/jholovacs/agenticSDR/releases/download/v0.1.26/AgenticSdr-0.1.26.msi) | `22976084c47854d2f582651e21c83bbd6b50621fdb2ee9dce921ef95826c79d5` | Installs/upgrades the **AgenticSdr** service in place; Start Menu opens the page |
| macOS Apple Silicon | [agenticsdr-0.1.26-osx-arm64.zip](https://github.com/jholovacs/agenticSDR/releases/download/v0.1.26/agenticsdr-0.1.26-osx-arm64.zip) | `70f7caac9aef37c47b0eca070bb16e0aa9107c88de996ec4078396045ad452d5` | Unzip, run `./AgenticSdr.Host`; `brew install librtlsdr` |
| macOS Intel | [agenticsdr-0.1.26-osx-x64.zip](https://github.com/jholovacs/agenticSDR/releases/download/v0.1.26/agenticsdr-0.1.26-osx-x64.zip) | `0617c21b2f70f94879cee98daa20f84b007f75d19ba3001b54e4ad9bd6f771ae` | Unzip, run `./AgenticSdr.Host`; `brew install librtlsdr` |

Full checksum file: [SHA256SUMS.txt](https://github.com/jholovacs/agenticSDR/releases/download/v0.1.26/SHA256SUMS.txt)

Verify after download:

```bash
sha256sum -c SHA256SUMS.txt
# Windows (PowerShell):
# Get-FileHash .\AgenticSdr-0.1.26.msi -Algorithm SHA256
```

## Quick start

1. Download the package for your OS from the table above (or the [release page](https://github.com/jholovacs/agenticSDR/releases/tag/v0.1.26)).
2. Install or unzip it.
3. Open http://127.0.0.1:5088
4. **Start radio** → **Known channels** → **NOAA weather** to confirm audio.

New to SDRs? Read the [beginner’s guide](https://github.com/jholovacs/agenticSDR/blob/main/GUIDE.md) in the repo.

## All releases

[Release list](https://github.com/jholovacs/agenticSDR/releases) — every merge publishes a new `v0.1.N` tag with the same four packages plus `SHA256SUMS.txt`.

## Build from source

See the [README](https://github.com/jholovacs/agenticSDR/blob/main/README.md#build-from-source) if you prefer to compile locally instead of using these installers.
