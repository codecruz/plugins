# codecruz plugins

[Website](https://codecruz.github.io/plugins/) · [Español](README.es.md)

Plugin catalogs for Claude Code and Codex by [codecruz](https://github.com/codecruz).
Each plugin lives in its own repository.

## Claude Code

```
/plugin marketplace add codecruz/plugins
```

Then install the ones you want and start a new session, or run
`/reload-plugins`.

| Plugin | What it does | Install |
| --- | --- | --- |
| [langstats](https://github.com/codecruz/langstats) ([website](https://codecruz.github.io/langstats/)) | Tracks the languages Claude works in and publishes them to your GitHub profile README. | `/plugin install langstats@codecruz` |
| [annotate](https://github.com/codecruz/annotate) ([website](https://codecruz.github.io/annotate/)) | Annotate your locally running site in the browser and let Claude carry out the notes. Checks contrast and the palette too. | `/plugin install annotate@codecruz` |

## Codex

[Annotate](https://github.com/codecruz/annotate) lets you leave notes on a local
site for Codex to apply. It requires Node.js 20 or later.

```sh
codex plugin marketplace add codecruz/plugins
codex plugin add annotate@codecruz
codex plugin add langstats@codecruz
```

In a new session, invoke `$annotate:annotate` and ask Codex to start annotating your
local site. Select **Send to Codex** when your notes are ready.

[Langstats](https://github.com/codecruz/langstats) tracks languages edited with
`apply_patch`. It requires Python 3.9 or later. Review its hooks in `/hooks`,
then use `$langstats:langstats` to configure the plugin or see your statistics.

## License

MIT
