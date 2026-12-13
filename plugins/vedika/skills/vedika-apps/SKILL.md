---
name: vedika-apps
description: Use when the person is writing an app, website or bot that calls the Vedika API for charts, panchang, matching, chat or reports, and needs correct authentication, sandbox use and request shapes.
---

# Build on the Vedika API

Read the current spec before writing a request: <https://api.vedika.io/openapi.json>. Use only the paths and fields
it lists. The MCP tool names and arguments are not REST paths or request bodies.

- **Sandbox first.** `https://api.vedika.io/sandbox` needs no key, is free and rate limited, and returns sample data
  that may ignore the input. Label it as sample data in the app.
- **Key on the server only.** Send `Authorization: Bearer <key>` from server code, read from an environment variable
  or secret store. Never put it in a page, a mobile app bundle, a URL or a log, and never commit it.
- **Never invent a value.** If a field is missing, show it as unavailable. Do not compute a tithi or a planet
  position in the app or with a language model.
- **Errors.** Do not retry 401 or 402. On 429 wait for the time the response gives. A billed POST is retried only
  with the same idempotency key, where the route accepts one.
- **Places.** `GET /v2/geocode/search`, then `GET /v2/geocode/resolve` with `birthDate` for the historical offset.
  Let the user pick when a name matches several places.

Ready-made kit and examples: <https://vedika.io/developers/kit>. Prices: <https://vedika.io/pricing>.
