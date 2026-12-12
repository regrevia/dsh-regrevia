# dsh-regrevia

Four DSH plugins that make an agent see and act. One install.

```bash
dsh plugin --profile desktop add dsh-regrevia   # desktop app
dsh plugin --profile web add dsh-regrevia       # dsh web
```

| package | what it does |
| --- | --- |
| [`envoy-dsh`](https://www.npmjs.com/package/envoy-dsh) | Reads what a plain fetch cannot: video and audio transcripts, PDFs, Office documents, image posts, pages behind a login. |
| [`oxrail-dsh`](https://www.npmjs.com/package/oxrail-dsh) | Drives the Chrome you are already signed in to. Forty browser tools over MCP stdio; every control comes back with a number and you click by that number. |
| [`dsh-unlag`](https://www.npmjs.com/package/dsh-unlag) | Hot-reloads plugin code without restarting the session. |
| [`dsh-inner-browser-use`](https://www.npmjs.com/package/dsh-inner-browser-use) | One tab inside the app instead of a separate browser window. |

Installing this package installs all four; each one also installs alone.

Every plugin published here, each with its install line: <https://regrevia.com/plugins/>

MIT.
