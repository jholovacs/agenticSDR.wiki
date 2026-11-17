# Downloads

**Latest release: [0.1.16](https://github.com/jholovacs/agenticSDR/releases/tag/v0.1.16)** (commit `d62c2302edd03db27393ed786f7191f3cf130413`)

Installers are built automatically on every merge to `main`. Version scheme: `0.1.<GitHub Actions run number>`.

## Packages

| Platform | File | SHA-256 | Notes |
| --- | --- | --- | --- |
| Debian / Ubuntu | [agenticsdr_0.1.16_amd64.deb](https://github.com/jholovacs/agenticSDR/releases/download/v0.1.16/agenticsdr_0.1.16_amd64.deb) | `3665f8c4ca17eb9c600bf7d874d2d10b3537b58c9bc5ef178484e25b707ee530` | `sudo apt install ./…` — asks for OpenAI endpoint; needs `librtlsdr0` |
| Windows x64 | [AgenticSdr-0.1.16.msi](https://github.com/jholovacs/agenticSDR/releases/download/v0.1.16/AgenticSdr-0.1.16.msi) | `489f7a3e02ce9f3cc00a602c16238c37605e8b80a226b06b4f89dff1715f1ffb` | Installs/upgrades the **AgenticSdr** service in place; Start Menu opens the page |
| macOS Apple Silicon | [agenticsdr-0.1.16-osx-arm64.zip](https://github.com/jholovacs/agenticSDR/releases/download/v0.1.16/agenticsdr-0.1.16-osx-arm64.zip) | `a72132f03be5c849d9fe07f34a188b3ceb79db2608c119840a5e895c0fa8023e` | Unzip, run `./AgenticSdr.Host`; `brew install librtlsdr` |
| macOS Intel | [agenticsdr-0.1.16-osx-x64.zip](https://github.com/jholovacs/agenticSDR/releases/download/v0.1.16/agenticsdr-0.1.16-osx-x64.zip) | `06e4d5c108f881a6c0eb4e7f841d9e51d145dc220065f3252a61a6de5787304a` | Unzip, run `./AgenticSdr.Host`; `brew install librtlsdr` |

Full checksum file: [SHA256SUMS.txt](https://github.com/jholovacs/agenticSDR/releases/download/v0.1.16/SHA256SUMS.txt)

Verify after download:

```bash
sha256sum -c SHA256SUMS.txt
# Windows (PowerShell):
# Get-FileHash .\AgenticSdr-0.1.16.msi -Algorithm SHA256
```

## Quick start

1. Download the package for your OS from the table above (or the [release page](https://github.com/jholovacs/agenticSDR/releases/tag/v0.1.16)).
2. Install or unzip it.
3. Open http://127.0.0.1:5088
4. **Start radio** → **Known channels** → **NOAA weather** to confirm audio.

New to SDRs? Read the [beginner’s guide](https://github.com/jholovacs/agenticSDR/blob/main/GUIDE.md) in the repo.

## All releases

[Release list](https://github.com/jholovacs/agenticSDR/releases) — every merge publishes a new `v0.1.N` tag with the same four packages plus `SHA256SUMS.txt`.

## Build from source

See the [README](https://github.com/jholovacs/agenticSDR/blob/main/README.md#build-from-source) if you prefer to compile locally instead of using these installers.
