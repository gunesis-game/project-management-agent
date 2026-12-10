# project-management-agent

A knowledge model for AI agents: small, exact, versioned knowledge that agents discover, navigate, apply and author.

Knowledge is organised by **subject**. Each subject is an ordered set of **sections** (perspectives on it), grounded in shared **contexts** (background) that carry **rules** (what holds of the subject). Together they form one layered graph that never loops back on itself. An agent finds a node, reads its detail, and steps upwards only when it needs more, so the knowledge it holds grows only as far as its task requires.

- [The knowledge model](docs/model.md): the single, canonical description of the model and how an AI agent uses it
- [AGENTS.md](AGENTS.md): rules for agents working in this repository
