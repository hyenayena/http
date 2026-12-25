# Client rules and internals

Back to the [README](../README.md).

## Rules the client applies

### Requests

- Only `http:` and `https:`.
- Credentials in the URL are refused; send an `Authorization` header.
- Header names must be tokens and values may not contain control characters (no header injection).
- `GET`/`HEAD` cannot carry a body.

### Redirects

The client follows them, not the library, and checks each hop again.

- 303 (and 301/302 after a POST) becomes GET without the body and its `content-*` headers; 307/308 keep method and body.
- Leaving the origin drops `authorization`, `cookie` and `proxy-authorization`.

### Blocked addresses

`src/client/address.ts`:

| Family | Blocked |
|---|---|
| IPv4 | `0/8`, `10/8`, `100.64/10`, `127/8`, `169.254/16`, `172.16/12`, `192.0.0/24`, the documentation ranges, `192.88.99/24`, `192.168/16`, `198.18/15`, multicast and `240/4` |
| IPv6 | `::`, `::1`, NAT64, `100::/64`, documentation, 6to4, `fc00::/7`, `fe80::/10`, `fec0::/10`, multicast |
| IPv4-mapped IPv6 | Matched against the IPv4 rules |

The client checks IP literals before every hop. The transport checks host names after DNS resolution, at connect time: every resolved address must be allowed. So a name or a redirect pointing inside is refused too.

## HTML to Markdown

`src/html/markdown.ts` is the only file importing `node-html-parser` and `node-html-markdown`.

1. **Picks the content:** the single `main`, `[role=main]` or `article` element when there is exactly one, else `body`.
2. **Drops:**
   - scripts, styles, `noscript`, `template`, SVG, canvas, frames;
   - forms and their controls;
   - `nav`, `footer`, `aside`, and navigation/banner/search/menu/dialog roles;
   - hidden and `aria-hidden` parts, and elements whose class contains `dropdown`;
   - Wikipedia `[edit]` links, images without `alt`, data URI images, link and image `title`s.
3. **Rewrites:** resolves relative `href`/`src` against `baseUrl`; turns layout tables (with a nested table or `role=presentation`) into plain blocks.
4. **Trims,** outside code fences: spaces at the edges of link and image text, and the cell padding the library adds to Markdown tables.

Typical savings:

| Page | HTML | Markdown |
|---|---|---|
| A docs page | 311 KiB | 5 KiB |
| A GitHub repo page | 594 KiB | 63 KiB |
| A long Wikipedia article | 950 KiB | 180 KiB (read in parts with `--from`) |

## Replacing the library

`src/client/undici.ts` is the only file that imports `undici`. It implements the `Transport` contract from `src/client/types.ts`:

- one hop, no redirects;
- refuse blocked addresses after DNS;
- enforce `maxBytes` while streaming;
- reject on `signal`;
- map library errors to `HttpError` `network`.

Another library means a new file with the same contract and a change of the default in `src/public.ts`. The client and the tests in `tests/client/client.test.ts` stay as they are.

## Limits and known risks

- **No domain allowlist:** you confirm every console request from the assistant, and the confirmation shows the whole line. `--file` can send any file yena can read once you confirm it.
- **Prompt injection:** response content is untrusted text for the assistant; it is only stripped of escapes. Markdown conversion does not make it safer: hidden or removed parts are dropped, but visible text is kept as written.
- **The HTML clean-up is heuristic:** a page that renders its content with JavaScript yields little text, and a site that puts content inside a dropped element (e.g. a `form` or a class with `dropdown`) loses it. `--raw` is the way out.
- **Proxies and compression:** `HTTP_PROXY` is not used. Responses are not decompressed beyond what the server sends unencoded (undici does not decode `content-encoding` in `request`).
- **DNS rebinding** between the guard's lookup and the connection is closed, because the guarded lookup is the one the connection uses. A host reachable through an allowed public address is not blocked.
