# Downloads

**Latest release: [0.1.2](https://github.com/jholovacs/agenticSDR/releases/tag/v0.1.2)** (commit `c35b6143c94cf1a1a77a83dee594ce9883b625ec`)

Installers are built automatically on every merge to `main`. Version scheme: `0.1.<GitHub Actions run number>`.

## Packages

| Platform | File | SHA-256 | Notes |
| --- | --- | --- | --- |
| Debian / Ubuntu | [agenticsdr_0.1.2_amd64.deb](https://github.com/jholovacs/agenticSDR/releases/download/v0.1.2/agenticsdr_0.1.2_amd64.deb) | `8c1dd0454b973c9df01a4994e8bfd23069b968fbbe20d0be7cf51292048a4e3f` | `sudo apt install ./…` — asks for OpenAI endpoint; needs `librtlsdr0` |
| Windows x64 | [AgenticSdr-0.1.2.msi](https://github.com/jholovacs/agenticSDR/releases/download/v0.1.2/AgenticSdr-0.1.2.msi) | `3c1486f42e75d8a6428926f9763e720c6c36b9b73adb88a76c1d8e164277fdbb` | Installs the **AgenticSdr** service; Start Menu opens the page |
| macOS Apple Silicon | [agenticsdr-0.1.2-osx-arm64.zip](https://github.com/jholovacs/agenticSDR/releases/download/v0.1.2/agenticsdr-0.1.2-osx-arm64.zip) | `c93e4f50397da8a1d64395dbfc3bc28a4a1c151b9b472945d9fd07025ca879c1` | Unzip, run `./AgenticSdr.Host`; `brew install librtlsdr` |
| macOS Intel | [agenticsdr-0.1.2-osx-x64.zip](https://github.com/jholovacs/agenticSDR/releases/download/v0.1.2/agenticsdr-0.1.2-osx-x64.zip) | `41eba3fd350259f7202e17d76195bdfcd12e8e2857191636811425e96ed198cf` | Unzip, run `./AgenticSdr.Host`; `brew install librtlsdr` |

Full checksum file: [SHA256SUMS.txt](https://github.com/jholovacs/agenticSDR/releases/download/v0.1.2/SHA256SUMS.txt)

Verify after download:

```bash
sha256sum -c SHA256SUMS.txt
# Windows (PowerShell):
# Get-FileHash .\AgenticSdr-0.1.2.msi -Algorithm SHA256
```

## Quick start

1. Download the package for your OS from the table above (or the [release page](https://github.com/jholovacs/agenticSDR/releases/tag/v0.1.2)).
2. Install or unzip it.
3. Open http://127.0.0.1:5088
4. **Start radio** → **Known channels** → **NOAA weather** to confirm audio.

New to SDRs? Read the [beginner’s guide](https://github.com/jholovacs/agenticSDR/blob/main/GUIDE.md) in the repo.

## All releases

[Release list](https://github.com/jholovacs/agenticSDR/releases) — every merge publishes a new `v0.1.N` tag with the same four packages plus `SHA256SUMS.txt`.

## Build from source

See the [README](https://github.com/jholovacs/agenticSDR/blob/main/README.md#build-from-source) if you prefer to compile locally instead of using these installers.
