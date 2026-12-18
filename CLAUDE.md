# tls-client-docs

GitBook documentation for `tls-client`, the shared library and the standalone API. Default branch `main`.

## Layout

- `SUMMARY.md`: table of contents. Every new page needs an entry there.
- `tls-client/`: Go library (options, profiles, cookie jar, proxies, websocket, protocol racing, …)
- `shared-library/`: shared library (exports, payload, response, language examples)
- `standalone-api-application/`: standalone API (configuration, endpoints, payload, response)

## Rules

- Every statement is derived from the current code in `tls-client` / `tls-client-api`, not from older docs.
- Payload and response pages match the JSON types in `tls-client/cffi_src/types.go`.
- Keep the existing GitBook markdown style of the neighbouring pages.
