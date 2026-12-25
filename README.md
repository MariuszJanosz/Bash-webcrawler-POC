# Simple bash web crawler POC.
Simple POC of bash web crawler that reuses one HTTP client and connection for all pages it crawls through instead of spawning new subshell in a loop.

As an example it downloads whole python documentation page by page.

|With one connection|With new connection for each page|
|--|--|
|1min 48s|6min 45s|

It eliminates (it happens once instead of once per loop iteration):
- HTTP client process creation
- DNS lookup
- TLS handshake
