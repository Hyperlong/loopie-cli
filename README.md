# Loopie CLI

Loopie is AI-native web analytics. The CLI instruments a web app, generates product semantics, and stands up a dashboard without leaving the terminal.

[Website](https://loopie.one) · [SDK](https://github.com/Hyperlong/loopie-sdk)

## Install

macOS and Linux:

```bash
bash init.sh
```

Windows (PowerShell):

```powershell
powershell -ExecutionPolicy Bypass -File .\init.ps1
```

Or run it without installing anything globally:

```bash
npx @loopie-sh/cli
```

The installer verifies the release checksum before it writes the binary. It installs to `~/.local/bin/loopie` on macOS and Linux, and to `%LOCALAPPDATA%\Loopie\bin\loopie.exe` on Windows, then adds that directory to your `PATH`.

## After install

The installer adds the Loopie AI skill to any global IDE environments it detects, so your coding agent can run the Loopie workflow directly. It also starts the local manual at [http://127.0.0.1:14188](http://127.0.0.1:14188), which documents commands, configuration, and the event model for your project.

```bash
loopie manual
```

## Typical workflow

```bash
loopie init                # attach Loopie to the project
loopie context generate    # derive project semantics
loopie dashboard init      # plan the dashboard
loopie dashboard apply     # publish it and print the dashboard URL
```

`loopie init` locates the product code, installs the web SDK, and verifies the injected script tag. `loopie dashboard init` writes a plan to `dashboard.json`, which you can review before applying it.

## Requirements

A 64-bit operating system. Supported targets are `darwin-amd64`, `darwin-arm64`, `linux-amd64`, `linux-arm64`, `windows-amd64`, and `windows-arm64`.

## Configuration

| Variable | Purpose |
| --- | --- |
| `LOOPIE_LOCAL_BINARY` | Install from a local build instead of downloading a release. Accepts a binary path or a directory; the newest binary in the directory wins. |
| `LOOPIE_INSTALL_BASEURL` | Download from a mirror that serves `loopie-<platform>-<arch>` binaries. |
| `LOOPIE_ALLOW_INSECURE_CUSTOM_INSTALL` | Set to `1` to skip checksum verification when using a custom mirror. Use it only with trusted local debug mirrors. |

## License

MIT
