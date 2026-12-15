# Vedika plugins

The [Vedika plugin](plugins/vedika/README.md) for Claude Code, Codex, Grok Build, Gemini CLI and Antigravity.

Claude Code:

```
/plugin marketplace add vedika-io/vedika-plugins
/plugin install vedika@vedika
```

Codex:

```
codex plugin marketplace add vedika-io/vedika-plugins
codex plugin add vedika@vedika
```

Grok Build:

```
grok plugin install vedika-io/vedika-plugins#plugins/vedika --trust
```

Gemini CLI:

```
gemini extensions install https://github.com/vedika-io/vedika-plugins
```

Antigravity:

```
agy plugin install https://github.com/vedika-io/vedika-plugins/plugins/vedika
```

## Two versions

`vedika` is the store version: the main tools, checked by the stores. `vedika-full` is for developers: every Vedika
tool, including the one that runs any operation by name. Both sign in with your own Vedika account. Install the full
one with `vedika-full@vedika` (Claude Code and Codex), `#plugins/vedika-full` (Grok Build) or
`.../plugins/vedika-full` (Antigravity).
