# Backend engineering

I build systems that move data between products. A question that comes up in sync engines is what to do with a child record when its parent hasn't arrived yet. I built Relayforge so you can reproduce that case locally and see exactly what the next sync does.

## Relayforge

[Relayforge](https://github.com/I-am-abhi/relayforge) is a connector marketplace and sync engine written in Go and SQLite. A Model Context Protocol (MCP) client operates it over stdio. Two synthetic feeds make the behavior easy to inspect.

- **Out-of-order records.** A child can be imported with a pending parent link. Each sync page stores its records, resolves available links and advances the checkpoint in one transaction. A checkpoint failure rolls back the page.
- **Connector upgrades.** Closing a listing blocks new installations. Existing workspaces can still install a patch and resume at their saved cursor.

From a clone, run `go run ./cmd/relayforge demo` to watch the MCP client sync both pages and upgrade the connector. [Sync implementation](https://github.com/I-am-abhi/relayforge/blob/main/internal/platform/sync.go) · [Failure and concurrency tests](https://github.com/I-am-abhi/relayforge/blob/main/internal/platform/platform_test.go)

## Developer tools

I also built a Markdown-to-PDF tool that renders Mermaid diagrams. It has a CLI, a VS Code extension and a web app. [MarkdownMermaidPDF](https://github.com/I-am-abhi/MarkdownMermaidPDF)
