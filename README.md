# http

An HTTP client for yena. Other modules send requests through its public entry instead of writing their own wrappers; the assistant (and you) use it from the console with the `http` command. Private, loopback and link-local addresses are refused by default.

| | |
|---|---|
| Category | `connector` |
| Commands | `http` |
| Skill | [skills/http/SKILL.md](skills/http/SKILL.md), how an assistant uses it |
| Depends on | `core` (`sanitizeBlock` from its kit `text.ts`, through `src/deps/core.ts`) |
| npm | `undici` ^8, `node-html-markdown` ^2, `node-html-parser` ^6, installed by the manifest's `install` script into the module's own `node_modules` |
| Data | none |
| For other modules | `src/public.ts` |

**More detail:** [docs/internals.md](docs/internals.md): redirect and address rules, the HTML conversion, how to replace the library, known risks.

## Commands

| Command | Assistant | What it does |
|---|---|---|
| `http get <url> [-H name:value]… [--json] [-i] [--raw] [--from <n>] [--timeout <s>]` | confirm | GET; prints `HTTP <status> · <size> · <ms>`, then the body (an HTML page as Markdown) |
| `http head <url> …` | confirm | HEAD |
| `http post\|put\|patch\|delete\|options <url> … [--file <path> \| --data <text…>]` | confirm | The other methods, with a body from a file or from the rest of the line |
| `http help` | safe | The generated help |

### Options

| Option | Meaning |
|---|---|
| `-H name:value`, `--header` | A header; repeatable. The value cannot contain spaces, because the console splits lines on whitespace |
| `--data <text…>` | The body: **the rest of the line**, joined by single spaces, so it must come last |
| `--file <path>` | The body: a file as is, at most 1 MiB; the path is relative to the yena root |
| `--json` | Checks that the body parses as JSON; sets `content-type: application/json` (when there is a body) and `accept: application/json` unless given |
| `-i`, `--include` | Also prints the response headers |
| `--raw` | Prints an HTML page as it came, without conversion |
| `--from <n>` | Shows a long text from that character on |
| `--timeout <s>` | Seconds, 1–600, default 30 |

### What is printed

- **HTML** (`text/html`, `application/xhtml+xml`, or no type and a body starting with `<!doctype html` or `<html`) is converted to Markdown, so a page does not flood the assistant's context. The output is a line `(HTML converted to Markdown, <size> -> <size>; --raw shows the source)`, `Title: …`, then the Markdown. If conversion fails, the source is shown with a note.
- **Text** (`text/*`, JSON, XML, JavaScript, form, YAML, GraphQL, or no type and no NUL byte) comes in parts of up to 20 Ki characters, ending at a line break when one is near. That fits core's 24 Ki output budget for the assistant.
- **A longer text** ends with `… N more characters; the next part: --from <offset>`. `--from <n>` counts characters of the Markdown when the page was converted; the request is sent again.
- **Other bodies** print `(binary body, N, not shown)`.
- **Responses over 4 MiB** fail.
- Everything printed goes through core's `sanitizeBlock`.

## For other modules

Add `"http": {"source": "http", "version": "^0.4.0"}` to `dependencies`, re-export what you use from `src/deps/http.ts`, and import `src/public.ts` there.

```ts
const http = createHttpClient({baseUrl: 'https://api.example.com/v1/', defaults: {headers: {authorization: `Bearer ${token}`}}});
const res = await http.post('items', {json: {name: 'x'}, throwOnStatus: true});
const item = res.json<{id: string}>();
const results = await http.all([{url: 'a'}, {url: 'b', method: 'DELETE'}], {concurrency: 4});
await http.close();
```

### `createHttpClient(options?)`

| Option | Meaning |
|---|---|
| `baseUrl` | Relative URLs are resolved against it |
| `defaults` | `headers`, `timeoutMs`, `maxBytes`, `redirects`, `throwOnStatus` |
| `allowPrivate` | For a module that calls a local service on purpose |
| `log` | A host `Logger`. Only method, status, size, redirects, ms and error codes are logged at debug, never URLs, headers or bodies |
| `transport` | Replaces the library |

### A request

`request(req)`, or the helpers `get`, `head`, `options`, `delete`, `post`, `put` and `patch(url, options)`.

| Field | Meaning |
|---|---|
| `method`, `url` | `url` is a string or `URL`, relative to `baseUrl` |
| `headers`, `query` | `query` takes values or arrays; `undefined` is skipped |
| `body` or `json` | `body` is a string or `Uint8Array` |
| `timeoutMs` | The whole request with redirects; default 30 s |
| `maxBytes` | Default 10 MiB |
| `redirects` | Default 5; 0 returns the 3xx |
| `throwOnStatus`, `signal` | Throw on a non-2xx status; cancel |

### A response

`HttpResponse` has `status`, `statusText` (often empty over HTTP/1.1 with undici), `ok` (2xx), `headers` (lower-case; repeats joined with `, `, `set-cookie` with `\n`), `body` (`Uint8Array`), `text()`, `json()`, `url` (final), `redirects` and `ms`.

Failures are `HttpError` with a `code`: `invalid-request`, `blocked`, `timeout`, `aborted`, `too-large`, `too-many-redirects`, `network`, `status` (with `status` and `response`) or `invalid-body` (from `json()`).

### Several requests

- `all(requests, {concurrency = 6, signal})` runs them in parallel, `sequence(requests, {signal})` one after another.
- Both resolve to `HttpResult[]` in input order (`{ok: true, response}` or `{ok: false, error}`) and never reject. The batch `signal` cancels what has not finished.

### Other exports

- `htmlToMarkdown(html, {baseUrl?})` returns `{title?, markdown}`.
- `isHtml(contentType, text?)` tells whether a body is HTML.
- `HTTP_METHODS`, `DEFAULTS`, `isBlockedAddress`, and the types (`Transport`, `TransportRequest`, `TransportResponse`, …).

## Development

`npm run typecheck`, `npm run test`, inside the yena tree (`tsc` and `tsx` come from `/app/node_modules`). Tests: `tests/client/{address,client,undici}.test.ts` (the undici tests use a local server), `tests/{args,commands,public}.test.ts`, `tests/html/markdown.test.ts`.
