# Vedika plugin

For Claude Code, Codex and Grok Build. It connects the assistant to the Vedika API's hosted MCP server and adds
guides for readings, Vastu and building apps.

## Install

Claude Code:

```
/plugin marketplace add vedika-io/vedika-plugins
/plugin install vedika@vedika
```

Codex and Grok Build: see the [repository README](https://github.com/vedika-io/vedika-plugins#readme).

## Sign in

The first time the server is used, your assistant opens a sign-in page on vedika.io. Paste your Vedika API key
there once. No key goes into a config file. Get an account and see prices at <https://vedika.io/pricing>.

## Cost

Most readings are billed to your Vedika wallet per call. Checking your balance is free.

## Try it

- "Show my Vedika wallet balance."
- "What is the panchang tomorrow in Mumbai?"
- "My kitchen is in the north-east. Is that a Vastu problem?"

## What is sent where

What you ask, including birth details, goes to the Vedika API at `mcp.vedika.io` and `api.vedika.io` to be
calculated. Privacy policy: <https://vedika.io/privacy>. Terms: <https://vedika.io/terms>. Support:
<https://vedika.io/contact>.

Astrology and Vastu results are traditional readings, not medical, legal, financial or engineering advice.
