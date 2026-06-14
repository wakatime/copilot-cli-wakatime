# GitHub Copilot CLI WakaTime

[WakaTime][wakatime] plugin for [GitHub Copilot CLI][copilot-cli].

The plugin installs [wakatime-cli][wakatime-cli] into `~/.wakatime/`, checks for CLI updates on session start, and syncs AI heartbeats after user prompts and file-edit tool events.

## Install

```sh
copilot plugin marketplace add wakatime/copilot-cli-wakatime
copilot plugin install copilot-cli-wakatime@wakatime
```

## Configuration

The plugin reads standard WakaTime settings from `~/.wakatime.cfg`.

Useful settings:

```ini
[settings]
api_key = XXXX
debug = true
proxy = https://user:pass@example.com:8080
```

Logs are written to `~/.wakatime/copilot-cli.log`.

[wakatime]: https://wakatime.com/
[copilot-cli]: https://github.com/features/copilot/cli
[wakatime-cli]: https://github.com/wakatime/wakatime-cli
