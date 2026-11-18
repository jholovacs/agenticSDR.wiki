# Downloads

**Latest release: [0.1.17](https://github.com/jholovacs/agenticSDR/releases/tag/v0.1.17)** (commit `908857d8e160ce2d7592685888f57b98399ed777`)

Installers are built automatically on every merge to `main`. Version scheme: `0.1.<GitHub Actions run number>`.

## Packages

| Platform | File | SHA-256 | Notes |
| --- | --- | --- | --- |
| Debian / Ubuntu | [agenticsdr_0.1.17_amd64.deb](https://github.com/jholovacs/agenticSDR/releases/download/v0.1.17/agenticsdr_0.1.17_amd64.deb) | `9989068e2c8eec796cac44fa354622c90b24ff919c1c3870a7829d25de27f747` | `sudo apt install ./…` — asks for OpenAI endpoint; needs `librtlsdr0` |
| Windows x64 | [AgenticSdr-0.1.17.msi](https://github.com/jholovacs/agenticSDR/releases/download/v0.1.17/AgenticSdr-0.1.17.msi) | `7e61ace35ea5ed0359896af9ec69f693508d388522b7c239e66826273725395a` | Installs/upgrades the **AgenticSdr** service in place; Start Menu opens the page |
| macOS Apple Silicon | [agenticsdr-0.1.17-osx-arm64.zip](https://github.com/jholovacs/agenticSDR/releases/download/v0.1.17/agenticsdr-0.1.17-osx-arm64.zip) | `15093cf96ecdc4cf810e40f93a5a0311b70704352830f03e12ca0f0e7956fd16` | Unzip, run `./AgenticSdr.Host`; `brew install librtlsdr` |
| macOS Intel | [agenticsdr-0.1.17-osx-x64.zip](https://github.com/jholovacs/agenticSDR/releases/download/v0.1.17/agenticsdr-0.1.17-osx-x64.zip) | `bd031b94a90780f8a0270e798455c9e6a4b7b756a4aae077d5a9708ffe7e8bd5` | Unzip, run `./AgenticSdr.Host`; `brew install librtlsdr` |

Full checksum file: [SHA256SUMS.txt](https://github.com/jholovacs/agenticSDR/releases/download/v0.1.17/SHA256SUMS.txt)

Verify after download:

```bash
sha256sum -c SHA256SUMS.txt
# Windows (PowerShell):
# Get-FileHash .\AgenticSdr-0.1.17.msi -Algorithm SHA256
```

## Quick start

1. Download the package for your OS from the table above (or the [release page](https://github.com/jholovacs/agenticSDR/releases/tag/v0.1.17)).
2. Install or unzip it.
3. Open http://127.0.0.1:5088
4. **Start radio** → **Known channels** → **NOAA weather** to confirm audio.

New to SDRs? Read the [beginner’s guide](https://github.com/jholovacs/agenticSDR/blob/main/GUIDE.md) in the repo.

## All releases

[Release list](https://github.com/jholovacs/agenticSDR/releases) — every merge publishes a new `v0.1.N` tag with the same four packages plus `SHA256SUMS.txt`.

## Build from source

See the [README](https://github.com/jholovacs/agenticSDR/blob/main/README.md#build-from-source) if you prefer to compile locally instead of using these installers.
