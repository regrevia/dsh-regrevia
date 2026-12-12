# dsh-regrevia

Four DSH plugins that make an agent see and act. One install.

```bash
dsh plugin --profile desktop add dsh-regrevia   # desktop app
dsh plugin --profile web add dsh-regrevia       # dsh web
```

What arrives with it:

| package | what it does |
| --- | --- |
| [`envoy-dsh`](https://www.npmjs.com/package/envoy-dsh) | Reads what a plain fetch cannot: video and audio transcripts, PDFs, Office documents, image posts, pages behind a login. |
| [`oxrail-dsh`](https://www.npmjs.com/package/oxrail-dsh) | Drives the Chrome you are already signed in to. Forty browser tools over MCP stdio; every control comes back with a number and you click by that number. |
| [`dsh-unlag`](https://www.npmjs.com/package/dsh-unlag) | Hot-reloads plugin code without restarting the session. |
| [`dsh-inner-browser-use`](https://www.npmjs.com/package/dsh-inner-browser-use) | One tab inside the app instead of a separate browser window. |

Installing this package installs all four; each one also installs alone.

## The rest of the set

Each of these installs on its own, with the same command shape:

| package | what it does | install |
| --- | --- | --- |
| [`oxrail`](https://www.npmjs.com/package/oxrail) | `npx oxrail-mcp` starts the same MCP server without a DSH plugin involved. | `npx oxrail-mcp` |
| [`dsh-fast-mode`](https://www.npmjs.com/package/dsh-fast-mode) | Prompt-side fast mode, a few switches that combine. | `dsh plugin --profile desktop add dsh-fast-mode` |
| [`dsh-lite-memory`](https://www.npmjs.com/package/dsh-lite-memory) | Project memory that answers with three cards and reads the body only when asked. | `dsh plugin --profile desktop add dsh-lite-memory` |
| [`dsh-pause-resume`](https://www.npmjs.com/package/dsh-pause-resume) | One button stops a running turn; resume it whenever. | `dsh plugin --profile desktop add dsh-pause-resume` |
| [`dsh-mobile-use`](https://www.npmjs.com/package/dsh-mobile-use) | A real phone mirrored live: tap it, circle a spot, send the circle back into the session. | `dsh plugin --profile desktop add dsh-mobile-use` |
| [`dsh-skill-wiser`](https://www.npmjs.com/package/dsh-skill-wiser) | Turns a flow you actually ran into one narrow skill. | `dsh plugin --profile desktop add dsh-skill-wiser` |
| [`dsh-github-overview`](https://www.npmjs.com/package/dsh-github-overview) | Reads traffic, visitors and npm downloads inside the session. | `dsh plugin --profile desktop add dsh-github-overview` |
| [`dsh-chat-link-actions`](https://www.npmjs.com/package/dsh-chat-link-actions) | Right-click a file or a path and hand it to an action you configured. | `dsh plugin --profile desktop add dsh-chat-link-actions` |
| [`dsh-lifeguard`](https://www.npmjs.com/package/dsh-lifeguard) | Crash logs become constraints: preflight, health check, self-repair. | `dsh plugin --profile desktop add dsh-lifeguard` |
| [`pianochart-dsh`](https://www.npmjs.com/package/pianochart-dsh) | One audio link in: staff images, numbered notation, MusicXML and MIDI out. | `dsh plugin --profile desktop add pianochart-dsh` |
| [`dsh-vantage`](https://www.npmjs.com/package/dsh-vantage) | What this turn asked, what it saw, what is still missing. | `dsh plugin --profile desktop add dsh-vantage` |
| [`pocket-harness`](https://www.npmjs.com/package/pocket-harness) | The desktop harness on your phone, sessions and queue state included. | `dsh plugin --profile desktop add pocket-harness` |

## After installing

The four plugins arrive disabled-by-default only where they need a mouse or a phone; check the profile's plugin list once, toggle what you want, and the tools show up in the next session.

```bash
dsh plugin --profile desktop list
```

Each plugin's own README carries the exact requirement it has (a Chromium, a paired phone, an API key). Nothing here writes to your config beyond the plugin list.

## More from the same author

Every plugin published here, each with its install line: <https://regrevia.com/plugins/>

Installing this package is the shortcut for the four that go together:

```bash
dsh plugin --profile desktop add dsh-regrevia
```

MIT.
