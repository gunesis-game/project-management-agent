# AGENTS.md

Rules for agents working in this repository.

## The specification stands alone

The specification in `docs/` describes project-management-mcp as a fresh design: an overview (`docs/README.md`), one document per module, and `docs/operations.md`. It knows other systems only through their public contracts.

- **One document per stand-alone module.** Each module document covers one module completely: its boundary, the modules it uses and is used by, its API (a typed interface and an equivalent HTTP API), behaviour, configuration, limits, how it runs alone, verification and source files. A module uses another only through that module's API. A change to a module's API updates both forms and every document that uses it, and keeps the dependency graph in `docs/README.md` free of cycles.

- **The messagebus contract is its published API reference:** <https://messagebus.gunesis.net/docs/> (machine-readable: <https://messagebus.gunesis.net/docs/openapi.json>). Everything the specification says about the messagebus (the event queue) must strictly comply with that reference:
  - use only the operations, request fields, headers, statuses and behaviours it documents;
  - handle every documented status the way the reference says to (for example, answer a `428` from `POST /publish` exactly as the reference describes);
  - never rely on behaviour the reference does not state.
- **When the specification and the reference disagree, the reference wins.** Read the reference again before changing anything that touches the messagebus, and bring the specification in line with it.
- **Never refer to the messagebus's source repository** — not in the specification, not in other files, and not as a source when working on them. Do not read its code, README or tests to learn how the messagebus behaves; the reference above is the only source.
- The specification does not mention any earlier project, its history or revisions of this document. It is written as a fresh start.
