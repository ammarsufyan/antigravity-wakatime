# Antigravity WakaTime

[WakaTime][wakatime] plugin for [Antigravity][antigravity] and [Antigravity CLI][antigravity-cli].

The plugin installs [wakatime-cli][wakatime-cli] into `~/.wakatime/`, checks GitHub Releases for wakatime-cli updates when a new session makes its first model invocation, and syncs AI heartbeats after model invocations and file-edit tool events. Hook payload and installation paths are used to identify whether the host is Antigravity or Antigravity CLI.

The hook runner is detached and passes hook payloads over a pipe. It does not create update markers, heartbeat state, or temporary payload files.
The hook command calls `node` directly, so the same command works in `cmd.exe` and in Unix-like shells.

## Install for Antigravity CLI

```sh
agy plugin install https://github.com/wakatime/antigravity-cli-wakatime
```

Restart Antigravity CLI after installing the plugin.

## Install for Antigravity

Clone or copy this plugin directory into Antigravity's global plugin directory:

```sh
mkdir -p ~/.gemini/config/plugins
git clone https://github.com/wakatime/antigravity-cli-wakatime ~/.gemini/config/plugins/antigravity-cli-wakatime
```

Restart Antigravity after installing the plugin.

## Configuration

The plugin reads standard WakaTime settings from `~/.wakatime.cfg`.

Useful settings:

```ini
[settings]
api_key = XXXX
debug = true
proxy = https://user:pass@example.com:8080
```

Logs are written to `~/.wakatime/antigravity-cli.log`.

The hooks need `node` in their `PATH`. If it is not there, replace
`node bin/antigravity-cli-wakatime.js --background` in `hooks.json` with
`scripts/run`, or with `scripts\run.cmd` on Windows. Both runners use `NODE_BIN`
when it is set to the absolute path of the Node.js executable, and `scripts/run`
also falls back to `nix run nixpkgs#nodejs` when `nix` is available.

[wakatime]: https://wakatime.com/
[antigravity]: https://antigravity.google/docs/plugins
[antigravity-cli]: https://antigravity.google/docs/cli-overview
[wakatime-cli]: https://github.com/wakatime/wakatime-cli
