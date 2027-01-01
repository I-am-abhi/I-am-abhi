# Abhisekh Bisoyi

I build backend services in Go, Java and Python. I work directly with customer teams to turn integration problems into software they can operate. My favourite problems start when a system has only part of the truth. What happens if a parent record arrives late, a page looks unchanged, or a customer needs a reply before a booking is confirmed?

## Three small systems you can run locally

### [Relayforge](https://github.com/I-am-abhi/relayforge) · Go, SQLite, MCP

A connector receives a task before its parent project. The first page records the unresolved link. When the parent arrives, the next page connects them. A failed checkpoint rolls back the whole page.

Run `go run ./cmd/relayforge demo` from the repository root. Watch the cursor survive a connector upgrade.

[Sync transaction](https://github.com/I-am-abhi/relayforge/blob/main/internal/platform/sync.go) · [Restart, rollback and concurrency tests](https://github.com/I-am-abhi/relayforge/blob/main/internal/platform/platform_test.go)

### [Kelvin Desk](https://github.com/I-am-abhi/kelvin-desk) · Go, customer operations

An offline review queue groups repeat requests, drafts routine updates and flags cases that need a person. The demo uses five fictional messages and sends nothing.

Run `go run . > review.html` and open the file. Compare a draft with a case held for review.

[Client pilot note](https://github.com/I-am-abhi/kelvin-desk/blob/main/CLIENT.md) · [Decision rules](https://github.com/I-am-abhi/kelvin-desk/blob/main/policy.go)

### [Folio Crawl](https://github.com/I-am-abhi/folio-crawl) · Go, HTTP caching

An unchanged index can still link to a changed document. The crawler saves outgoing links with HTTP validators so a 304 response still lets it revisit the child pages.

Run `go test -run TestReplayDemo -v` to compare two crawls without a live site.

[LinkedIn](https://www.linkedin.com/in/abhisekh-bisoyi/)
