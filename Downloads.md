# Downloads

**Latest release: [0.1.22](https://github.com/jholovacs/agenticSDR/releases/tag/v0.1.22)** (commit `da2aad7d215b9f2d1fc62dc711b82823dd49766d`)

Installers are built automatically on every merge to `main`. Version scheme: `0.1.<GitHub Actions run number>`.

## Packages

| Platform | File | SHA-256 | Notes |
| --- | --- | --- | --- |
| Debian / Ubuntu | [agenticsdr_0.1.22_amd64.deb](https://github.com/jholovacs/agenticSDR/releases/download/v0.1.22/agenticsdr_0.1.22_amd64.deb) | `cfa0aab68bd4cecadc651a0b1d31a7d5a7db1783ce1423a2a96b43665c4616cf` | `sudo apt install ./…` — asks for OpenAI endpoint; needs `librtlsdr0` |
| Windows x64 | [AgenticSdr-0.1.22.msi](https://github.com/jholovacs/agenticSDR/releases/download/v0.1.22/AgenticSdr-0.1.22.msi) | `61a05c32c330a4bd477458d4aa219dc465e3dbb51ffffdea05a9b4f3932963d0` | Installs/upgrades the **AgenticSdr** service in place; Start Menu opens the page |
| macOS Apple Silicon | [agenticsdr-0.1.22-osx-arm64.zip](https://github.com/jholovacs/agenticSDR/releases/download/v0.1.22/agenticsdr-0.1.22-osx-arm64.zip) | `e14ea6d6b8dc3f54fdf0043301158969f8d54d5f7d767dbfbf5adb3dfa338457` | Unzip, run `./AgenticSdr.Host`; `brew install librtlsdr` |
| macOS Intel | [agenticsdr-0.1.22-osx-x64.zip](https://github.com/jholovacs/agenticSDR/releases/download/v0.1.22/agenticsdr-0.1.22-osx-x64.zip) | `756e072a7c2d90d5e718184d2164be7d040c49fae100a7e1c0f968cfd59d6e95` | Unzip, run `./AgenticSdr.Host`; `brew install librtlsdr` |

Full checksum file: [SHA256SUMS.txt](https://github.com/jholovacs/agenticSDR/releases/download/v0.1.22/SHA256SUMS.txt)

Verify after download:

```bash
sha256sum -c SHA256SUMS.txt
# Windows (PowerShell):
# Get-FileHash .\AgenticSdr-0.1.22.msi -Algorithm SHA256
```

## Quick start

1. Download the package for your OS from the table above (or the [release page](https://github.com/jholovacs/agenticSDR/releases/tag/v0.1.22)).
2. Install or unzip it.
3. Open http://127.0.0.1:5088
4. **Start radio** → **Known channels** → **NOAA weather** to confirm audio.

New to SDRs? Read the [beginner’s guide](https://github.com/jholovacs/agenticSDR/blob/main/GUIDE.md) in the repo.

## All releases

[Release list](https://github.com/jholovacs/agenticSDR/releases) — every merge publishes a new `v0.1.N` tag with the same four packages plus `SHA256SUMS.txt`.

## Build from source

See the [README](https://github.com/jholovacs/agenticSDR/blob/main/README.md#build-from-source) if you prefer to compile locally instead of using these installers.
