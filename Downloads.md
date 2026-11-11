# Downloads

**Latest release: [0.1.4](https://github.com/jholovacs/agenticSDR/releases/tag/v0.1.4)** (commit `fc32bd1ac67f3d8deae7a32c3a420e5e379093a3`)

Installers are built automatically on every merge to `main`. Version scheme: `0.1.<GitHub Actions run number>`.

## Packages

| Platform | File | SHA-256 | Notes |
| --- | --- | --- | --- |
| Debian / Ubuntu | [agenticsdr_0.1.4_amd64.deb](https://github.com/jholovacs/agenticSDR/releases/download/v0.1.4/agenticsdr_0.1.4_amd64.deb) | `f89f1cb491aed9465981654e8e92be3e110475c009a3653d762e73684f645eac` | `sudo apt install ./…` — asks for OpenAI endpoint; needs `librtlsdr0` |
| Windows x64 | [AgenticSdr-0.1.4.msi](https://github.com/jholovacs/agenticSDR/releases/download/v0.1.4/AgenticSdr-0.1.4.msi) | `f557d4d80d320824036e4158187e737311622255fd2700aeeb8300628fe12a90` | Installs/upgrades the **AgenticSdr** service in place; Start Menu opens the page |
| macOS Apple Silicon | [agenticsdr-0.1.4-osx-arm64.zip](https://github.com/jholovacs/agenticSDR/releases/download/v0.1.4/agenticsdr-0.1.4-osx-arm64.zip) | `77e993502c7b4989e32d9d1a1b86b6133d932ea90da5dfa45dc1160848178758` | Unzip, run `./AgenticSdr.Host`; `brew install librtlsdr` |
| macOS Intel | [agenticsdr-0.1.4-osx-x64.zip](https://github.com/jholovacs/agenticSDR/releases/download/v0.1.4/agenticsdr-0.1.4-osx-x64.zip) | `43d94a6ce0d3a9a0ca808a953faafd337e09ef07147b295e9ee6e65ebc5942d4` | Unzip, run `./AgenticSdr.Host`; `brew install librtlsdr` |

Full checksum file: [SHA256SUMS.txt](https://github.com/jholovacs/agenticSDR/releases/download/v0.1.4/SHA256SUMS.txt)

Verify after download:

```bash
sha256sum -c SHA256SUMS.txt
# Windows (PowerShell):
# Get-FileHash .\AgenticSdr-0.1.4.msi -Algorithm SHA256
```

## Quick start

1. Download the package for your OS from the table above (or the [release page](https://github.com/jholovacs/agenticSDR/releases/tag/v0.1.4)).
2. Install or unzip it.
3. Open http://127.0.0.1:5088
4. **Start radio** → **Known channels** → **NOAA weather** to confirm audio.

New to SDRs? Read the [beginner’s guide](https://github.com/jholovacs/agenticSDR/blob/main/GUIDE.md) in the repo.

## All releases

[Release list](https://github.com/jholovacs/agenticSDR/releases) — every merge publishes a new `v0.1.N` tag with the same four packages plus `SHA256SUMS.txt`.

## Build from source

See the [README](https://github.com/jholovacs/agenticSDR/blob/main/README.md#build-from-source) if you prefer to compile locally instead of using these installers.
