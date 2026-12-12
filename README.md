# UNCLI's plugin hub

Provider plugins for [UNCLI](https://github.com/harvey-withington/uncli): more AI coding CLIs, as plugins the community makes, tests and shares. UNCLI lists them in **Settings → AI Providers → Plugin hub**, where one click installs one.

| Plugin | CLI | Installed from |
| --- | --- | --- |
| [codex](plugins/codex) | OpenAI's Codex, through codex-acp | npm |
| [copilot](plugins/copilot) | GitHub Copilot CLI | GitHub releases |
| [gemini](plugins/gemini) | Google's Gemini CLI | npm |
| [grok](plugins/grok) | xAI's Grok Build | x.ai |
| [opencode](plugins/opencode) | OpenCode | GitHub releases |
| [kilo](plugins/kilo) | Kilo Code | GitHub releases |
| [goose](plugins/goose) | Block's goose (Windows) | GitHub releases |
| [cursor](plugins/cursor) | Cursor Agent (Windows) | cursor.com |
| [qwen-code](plugins/qwen-code) | Qwen Code | npm |
| [cline](plugins/cline) | Cline | npm |

Each plugin's status in UNCLI comes from people's reports, for its manifest as it is now: **Tested** once someone says it works, **Broken** when the latest report says it doesn't, **Untested** until then. A changed manifest starts untested again.

## Safety

- A plugin is a `provider.yaml`: data UNCLI reads, never code it runs. It says where the CLI is downloaded from, with the checksum the download must match, and how to run it.
- An installed plugin does nothing until you enable it, after UNCLI shows you where it downloads from and what it runs. Enabling approves that exact manifest: if it changes, it's disabled until you look again.
- An npm plugin installs exactly the packages its `package-lock.json` pins, with UNCLI's own Node and no install scripts.
- Every change here is a pull request a maintainer reviews. Nothing in an issue is ever run.

## Taking part

You don't need to know git:

- **Say how a plugin went.** In UNCLI, under the plugin in Settings → AI Providers, press **It works** or **It doesn't work**. A filled-in report opens on GitHub; add what happened and submit it.
- **Share a plugin**, new or improved. Put its folder in UNCLI's `providers` folder, press **Check for new plugins**, try it, then press **Share to the hub** under it. The submission form opens with the manifest filled in.

A bot checks each issue as UNCLI would load the plugin and opens a pull request, or comments with what to fix. For writing a manifest, see [PLUGINS.md](https://github.com/harvey-withington/uncli/blob/main/docs/PLUGINS.md).

## The repository

- `plugins/<id>/provider.yaml`: the manifest, in the folder named after its id.
- `plugins/<id>/plugin.json`: its description, homepage, maintainers and reports, which the bot keeps.
- `plugins/<id>/package-lock.json`: for an npm plugin, made by the bot (`uncli-plugin lock`).

The workflows run UNCLI's own tooling, `uncli-plugin` (in UNCLI's `app/cmd/uncli-plugin`): **Validate** checks every plugin, **Submission** turns issues into pull requests, and **Release** publishes the index UNCLI reads (`index.json` in the [`latest` release](../../releases/tag/latest)) when the plugins change.

To check plugins locally, with Go installed:

```
go run github.com/harvey-withington/uncli/app/cmd/uncli-plugin@main check plugins
```

Plugins describe third-party CLIs; each CLI is its maker's, under its own licence and terms. This repository's own files are MIT licensed.
