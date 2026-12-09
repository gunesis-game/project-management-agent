# project-management-mcp

An MCP server for focused, content-addressed knowledge and rules. Knowledge is read and written as JSON records over one pub/sub channel on the messagebus, used only as its [API reference](https://messagebus.gunesis.net/docs/) describes it.

The specification is split into stand-alone modules. Each module has its own document and its own API (a typed interface and an equivalent HTTP API), and can run on its own.

- [System overview](docs/README.md): purpose, terminology, the module map and dependency graph, module API conventions and deployment modes
- [gateway](docs/gateway.md): the public MCP interface, its five tools, validation, errors and guides
- [access](docs/access.md): authentication, scopes, rate limits, concurrency and security diagnostics
- [knowledge-engine](docs/knowledge-engine.md): the knowledge model; search, read and write
- [markdown-codec](docs/markdown-codec.md): canonical Markdown ↔ JSON, strict JSON, rule schemas and content ids
- [record-channel](docs/record-channel.md): knowledge records over the messagebus channel
- [operations](docs/operations.md): stages, composition and hosts, configuration, deployment and verification
- [AGENTS.md](AGENTS.md): rules for agents working on the specification
