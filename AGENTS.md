# AGENTS.md

Rules for agents working in this repository.

## The model stands alone

`docs/model.md` is the single, canonical description of the knowledge model of project-management-mcp and of how an AI agent uses it. It is the only document in `docs/`.

- **One document.** Everything about the model lives in `docs/model.md`. Do not split it into further documents or add others beside it in `docs/`.
- **Model only.** It describes what knowledge is, how it is shaped, how it changes, and how an agent discovers, navigates, applies and authors it. It says nothing about how the model is realised: no architecture, modules, APIs, transports, protocols, wire formats, storage, infrastructure, deployment or code examples.
- **Coherent as a whole.** A change to one part updates every part it affects — the concepts table, the sections that depend on it, the description of how an AI uses the model, and the invariants — so the document never contradicts itself.
- **Rules are knowledge, never instructions.** Keep the model's rules bounded by the subject of the knowledge they belong to, written about the subject in the third person, and never addressed to the reader.
- **A fresh start.** The document does not mention any earlier project, its history or revisions of the document itself.
