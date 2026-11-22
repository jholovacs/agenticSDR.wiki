# Downloads

**Latest release: [0.1.21](https://github.com/jholovacs/agenticSDR/releases/tag/v0.1.21)** (commit `0ab83a7e5bcf9c890e048a4d6a74aa29ca4c413a`)

Installers are built automatically on every merge to `main`. Version scheme: `0.1.<GitHub Actions run number>`.

## Packages

| Platform | File | SHA-256 | Notes |
| --- | --- | --- | --- |
| Debian / Ubuntu | [agenticsdr_0.1.21_amd64.deb](https://github.com/jholovacs/agenticSDR/releases/download/v0.1.21/agenticsdr_0.1.21_amd64.deb) | `35eef419b4a1857c19cfb7ef1626c4882fd531b4b9eef8ca32c2b534a51fc7c5` | `sudo apt install ./…` — asks for OpenAI endpoint; needs `librtlsdr0` |
| Windows x64 | [AgenticSdr-0.1.21.msi](https://github.com/jholovacs/agenticSDR/releases/download/v0.1.21/AgenticSdr-0.1.21.msi) | `c27748d505d113bf459e8aaebdad8e10913aa0ff1842fdbc18f3e22908a60fef` | Installs/upgrades the **AgenticSdr** service in place; Start Menu opens the page |
| macOS Apple Silicon | [agenticsdr-0.1.21-osx-arm64.zip](https://github.com/jholovacs/agenticSDR/releases/download/v0.1.21/agenticsdr-0.1.21-osx-arm64.zip) | `c806ee3d5719474739c49a9bbb7dd25aafb99562dfad042903df8ff9b3a43f74` | Unzip, run `./AgenticSdr.Host`; `brew install librtlsdr` |
| macOS Intel | [agenticsdr-0.1.21-osx-x64.zip](https://github.com/jholovacs/agenticSDR/releases/download/v0.1.21/agenticsdr-0.1.21-osx-x64.zip) | `cb934da3e5df58f6f38d2860f0d793f229fe85600aadb356102e6152d2cc2ca7` | Unzip, run `./AgenticSdr.Host`; `brew install librtlsdr` |

Full checksum file: [SHA256SUMS.txt](https://github.com/jholovacs/agenticSDR/releases/download/v0.1.21/SHA256SUMS.txt)

Verify after download:

```bash
sha256sum -c SHA256SUMS.txt
# Windows (PowerShell):
# Get-FileHash .\AgenticSdr-0.1.21.msi -Algorithm SHA256
```

## Quick start

1. Download the package for your OS from the table above (or the [release page](https://github.com/jholovacs/agenticSDR/releases/tag/v0.1.21)).
2. Install or unzip it.
3. Open http://127.0.0.1:5088
4. **Start radio** → **Known channels** → **NOAA weather** to confirm audio.

New to SDRs? Read the [beginner’s guide](https://github.com/jholovacs/agenticSDR/blob/main/GUIDE.md) in the repo.

## All releases

[Release list](https://github.com/jholovacs/agenticSDR/releases) — every merge publishes a new `v0.1.N` tag with the same four packages plus `SHA256SUMS.txt`.

## Build from source

See the [README](https://github.com/jholovacs/agenticSDR/blob/main/README.md#build-from-source) if you prefer to compile locally instead of using these installers.
