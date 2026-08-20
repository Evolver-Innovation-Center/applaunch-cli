# applaunch CLI

Official CLI for [AppLaunch](https://applaunch.cloud) — deploy and operate your
services from the terminal.

Source lives in the AppLaunch monorepo (`cli/applaunch`); this repository hosts
binary releases.

## Install

Download the binary for your platform from the
[latest release](https://github.com/Evolver-Innovation-Center/applaunch-cli/releases/latest),
rename it to `applaunch`, make it executable, and put it on your `PATH`:

```bash
# linux (amd64)
curl -L -o applaunch https://github.com/Evolver-Innovation-Center/applaunch-cli/releases/latest/download/applaunch-linux-amd64
# macOS (Apple Silicon)
curl -L -o applaunch https://github.com/Evolver-Innovation-Center/applaunch-cli/releases/latest/download/applaunch-darwin-arm64

chmod +x applaunch && sudo mv applaunch /usr/local/bin/
```

Windows: download `applaunch-windows-amd64.exe`, rename to `applaunch.exe`, and
add its folder to `PATH`.

## Quick start

```bash
applaunch login          # paste an API token from console Settings → API Tokens
applaunch ls             # list your services
applaunch logs api -f    # tail logs
applaunch scale api 3    # needs a write-scoped token
```

Full docs: https://applaunch.cloud/docs/cli-and-mcp
