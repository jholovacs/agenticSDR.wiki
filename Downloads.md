# Downloads

**Latest release: [0.1.19](https://github.com/jholovacs/agenticSDR/releases/tag/v0.1.19)** (commit `ba76daef3068218dc6abc6f4a642bc4ec39b5f2b`)

Installers are built automatically on every merge to `main`. Version scheme: `0.1.<GitHub Actions run number>`.

## Packages

| Platform | File | SHA-256 | Notes |
| --- | --- | --- | --- |
| Debian / Ubuntu | [agenticsdr_0.1.19_amd64.deb](https://github.com/jholovacs/agenticSDR/releases/download/v0.1.19/agenticsdr_0.1.19_amd64.deb) | `a23c779cf2470a93ef0a586548ed9023fb8ca88669860d502e185575ca4e063f` | `sudo apt install ./…` — asks for OpenAI endpoint; needs `librtlsdr0` |
| Windows x64 | [AgenticSdr-0.1.19.msi](https://github.com/jholovacs/agenticSDR/releases/download/v0.1.19/AgenticSdr-0.1.19.msi) | `d1d04fdefa36ffbe9d53691dd59364a6260a494580de5715fc7c37f36811811d` | Installs/upgrades the **AgenticSdr** service in place; Start Menu opens the page |
| macOS Apple Silicon | [agenticsdr-0.1.19-osx-arm64.zip](https://github.com/jholovacs/agenticSDR/releases/download/v0.1.19/agenticsdr-0.1.19-osx-arm64.zip) | `be838e83becd461d427c5e4c00df5f02205e84403f4c8303bb9075c019f65c68` | Unzip, run `./AgenticSdr.Host`; `brew install librtlsdr` |
| macOS Intel | [agenticsdr-0.1.19-osx-x64.zip](https://github.com/jholovacs/agenticSDR/releases/download/v0.1.19/agenticsdr-0.1.19-osx-x64.zip) | `b7b9530a71ed81ff5da94a698405a5bdb91a89d5dd71d55ea7fcfbbb44199570` | Unzip, run `./AgenticSdr.Host`; `brew install librtlsdr` |

Full checksum file: [SHA256SUMS.txt](https://github.com/jholovacs/agenticSDR/releases/download/v0.1.19/SHA256SUMS.txt)

Verify after download:

```bash
sha256sum -c SHA256SUMS.txt
# Windows (PowerShell):
# Get-FileHash .\AgenticSdr-0.1.19.msi -Algorithm SHA256
```

## Quick start

1. Download the package for your OS from the table above (or the [release page](https://github.com/jholovacs/agenticSDR/releases/tag/v0.1.19)).
2. Install or unzip it.
3. Open http://127.0.0.1:5088
4. **Start radio** → **Known channels** → **NOAA weather** to confirm audio.

New to SDRs? Read the [beginner’s guide](https://github.com/jholovacs/agenticSDR/blob/main/GUIDE.md) in the repo.

## All releases

[Release list](https://github.com/jholovacs/agenticSDR/releases) — every merge publishes a new `v0.1.N` tag with the same four packages plus `SHA256SUMS.txt`.

## Build from source

See the [README](https://github.com/jholovacs/agenticSDR/blob/main/README.md#build-from-source) if you prefer to compile locally instead of using these installers.
