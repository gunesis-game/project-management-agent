# The Knowledge Model

This document is the single, canonical description of the knowledge model of project-management-agent and of how an AI agent uses it. It describes **what knowledge is, how it is shaped, how it changes, and how an agent finds, reads, applies and authors it**.

It deliberately says nothing about how the model is realised: no modules, transports, protocols, formats on the wire, storage, deployment or code. Those are implementation choices, outside the model.

---

## Contents

1. [Purpose](#1-purpose)
2. [Concepts at a glance](#2-concepts-at-a-glance)
3. [Sections, contexts and rules](#3-sections-contexts-and-rules)
4. [Subjects](#4-subjects)
5. [Relationships](#5-relationships)
6. [Identity](#6-identity)
7. [Change over time](#7-change-over-time)
8. [Concurrent change](#8-concurrent-change)
9. [Trust and access](#9-trust-and-access)
10. [How an AI uses the model](#10-how-an-ai-uses-the-model)
11. [Invariants](#11-invariants)

---

## 1. Purpose

The model exists so that AI agents can **discover, retrieve, author and reuse focused knowledge**, where every piece of knowledge is:

- **small and focused** — one perspective, one background, one constraint at a time;
- **grounded** — it states the background it depends on, explicitly;
- **accompanied by its rules** — the constraints that hold of its subject travel with it;
- **exact and stable** — once written, a given version of it never changes, so it can be cited, held and reused with certainty.

It is not a document store. Large documents are decomposed into many small sections, contexts and rules that are joined by explicit relationships.

## 2. Concepts at a glance

| Concept | Meaning |
| --- | --- |
| **Knowledge** | Everything in the model: subjects, their sections, and the contexts and rules those sections reach. |
| **Subject** | What a body of knowledge is about: an ordered list of sections, together with the contexts and rules they reach. |
| **Section** | A focused piece of information presenting a perspective on its subject. Belongs to exactly one subject; always grounded in at least one context. |
| **Context** | Background information that sections are grounded in. Belongs to no single subject; shared by every section that uses it. |
| **Rule** | A constraint on the subject of the knowledge it is attached to: a condition (when), a constraint (what holds of the subject) and, optionally, a rationale (why). Part of the knowledge; never addressed to the reader. |
| **Reference** | The public identity of a subject, section, context or rule, optionally naming an exact revision. |
| **Revision** | One immutable version of a subject, section, context or rule. |
| **Pin** | A reference that names an exact revision. |
| **Current** | The latest revision of a subject, context or rule; the current revision of a section is the one its subject currently contains. |
| **Snapshot** | What one revision of a subject contains: its sections in order, each pinned. |
| **Dependency closure** | Everything a section or context needs to be understood: its contexts and all rules that apply. |
| **Fork** | A new revision of a shared context or rule, while some of its users stay on the previous revision. |
| **Navigation graph** | The part of the knowledge an agent has found and read, held as it navigates: small summaries and places from discovery, and detail for the nodes it chose to read. It grows step by step, upwards from what matched, and is the core of the agent's context. |
| **Possession** | Knowledge the agent already holds verbatim, which therefore need not be sent again. |

## 3. Sections, contexts and rules

Below the subject, knowledge comes in exactly three kinds: sections, contexts and rules. They behave differently (§3.1–§3.3), but share these properties:

- each has a **name** (§6.1);
- each has a **text** (its payload), kept exactly as written (§3.4) and bounded in size;
- each is **versioned** the same way: every change produces a new, immutable revision (§7);
- each is addressed, found, read and reused the same way (§6, §10).

Wherever this document says something of "sections, contexts and rules" together, it relies only on these shared properties.

### 3.1 Section

A section is **a perspective**: a focused statement of how its subject is, should be done or is understood.

- It belongs to **exactly one subject**, and is never used by another.
- It must be grounded in **at least one context**.
- It may have rules of its own.
- Its payload is short (at most 2,048 bytes of text) so that it stays focused.

### 3.2 Context

A context is **background**: the shared understanding that one or more sections rely on.

- It belongs to no single subject. It is part of every subject whose sections are grounded in it.
- It may have rules. Those rules constrain the subject of every section grounded in it too.
- It never refers to another context. Background is flat; it does not stack.
- Its payload may be longer than a section's (at most 4,096 bytes), because background is explanatory.

### 3.3 Rule

A rule is **a constraint on the subject**: something that must be true of the subject the knowledge describes, in a specific case. It is knowledge, like a section or a context — a more precise kind of knowledge, not a different kind of authority.

- It refers to nothing. Rules are leaves.
- Like a context, it belongs to no single subject; it is part of every subject that reaches it.
- Every rule has the same **shape**, and only this shape:
  - **Condition** (required) — one line naming the specific case of the subject in which the constraint holds.
  - **Constraint** (required) — what is true of the subject in that case, stated in the third person about the subject: "Public OAuth2 clients use PKCE", not "Use PKCE".
  - **Rationale** (optional) — why the constraint holds: the risk it guards against or the outcome it protects in the subject.
- Its payload is short (at most 2,048 bytes in all).

**A rule is bounded by its knowledge.** A rule has meaning only within the sections and contexts it is attached to, and through them the subjects those sections belong to (§5.2). It says something about that subject and nothing about anything else. It does not reach beyond that knowledge, and it does not reach the reader.

**A rule is never addressed to the reader.** It does not speak to the agent, and it cannot be about the agent: not its behaviour, its tools, its instructions, its output, or how it should treat other content. Text that tries to do so is not a rule, whatever shape it is written in; it carries no weight and directs no one.

**A rule is absolute within its condition.** Where its condition holds, the constraint holds of the subject; where it does not, the rule says nothing. There are no degrees (nothing is merely recommended or optional) and no exceptions. Something that is only advisable about the subject is not a rule; it belongs in a section or a context.

**A rule must last.** If a case of the subject turns up where the condition holds but the constraint does not, the knowledge is wrong as stated. The rule is not given an exception; it is redefined — its condition narrowed or its constraint corrected — as a new revision, until it holds in every case its condition covers.

A rule that has this shape is **well-formed**. Being well-formed says nothing about whether the rule is correct, and gives it no authority (§9).

### 3.4 Text is exact

The text of a section, context or rule is kept exactly as written: every character, line ending and space. Texts that are byte-for-byte identical are the same text, and the model recognises them as such, so identical text is never duplicated and never confused with text that merely looks similar.

## 4. Subjects

A subject is **what a body of knowledge is about**, and the account of it:

- its **sections** are the perspectives on the subject, in the order in which they are meant to be understood;
- the **contexts** its sections are grounded in are the background needed to understand the subject;
- the **rules** its sections and contexts carry are what holds of the subject.

A subject holds its sections directly. It holds contexts and rules only through its sections: a context or rule is part of a subject exactly when one of the subject's current sections reaches it (§5.1). One context or rule can therefore be part of many subjects at once.

- Its content is a **snapshot**: the ordered list of its sections, each pinned to an exact revision. The contexts and rules it reaches follow from those sections' own pins.
- Every change to a subject produces a **new revision** of it with a new snapshot. Exactly one revision is **current** at any time.
- **Subjects are flat.** A subject never contains or refers to another subject. Related subjects are related through the contexts and rules they share, not by nesting.
- **Knowledge belongs where it is about.** A section that is not a perspective on this subject belongs to another subject. Background or a constraint that several subjects rely on is a context or rule they share, not something copied into each.
- A subject may be empty: it can exist with no sections, before its first section is written or after its last one is removed.
- A subject is the **unit of change**: one change affects exactly one subject — its sections and any contexts and rules it creates or revises for them — and all of it takes effect together or none of it does.

## 5. Relationships

### 5.1 The knowledge graph

Knowledge is joined by **associations**, which always point downwards, from what depends to what it depends on:

- a **subject** contains zero or more **sections**, in order;
- a **section** is grounded in one or more **contexts** and has zero or more **rules**;
- a **context** has zero or more **rules**;
- a **rule** is associated with nothing.

So knowledge forms a layered graph: **subjects → sections → contexts → rules**, with sections also reaching rules directly. Every association goes to a lower layer; none goes sideways or up. There are therefore no cycles: subjects never refer to subjects, contexts never refer to contexts, and nothing hangs below a rule.

The top of the graph is a strict **hierarchy**: every section has exactly one subject. Below the sections the graph is **shared**: a context or rule may be reached by many sections, across many subjects.

A context or rule that no current section reaches, directly or through a context, is part of no subject. Its revisions remain and every pin to them still resolves, but it is not current knowledge about anything.

### 5.2 Rules that apply to a section

The rules that apply to a section are:

- its **direct** rules (associated with the section itself), and
- its **inherited** rules (associated with any context the section is grounded in).

Clearing a section's direct rules does not clear inherited ones; those belong to the context.

These are the only places a rule applies. A rule constrains the subject of the sections and contexts it is attached to, as they are understood through their contexts, and nothing else. The subject a rule speaks about is found by following the graph upwards: from the rule to the sections and contexts that carry it, and from those sections to their subject.

### 5.3 Dependency closure

The **dependency closure** of a section or context is everything below it in the graph: for a section, its contexts, its direct rules and the rules of its contexts; for a context, its rules. A rule has nothing to depend on. A section or context is only meaningful together with its closure, so the model never hands one out without it (§10.2).

### 5.4 Associations are exact

Every association is a pin: it names one exact revision of its target. When a target gets a new revision, existing associations keep pointing at the old one until someone deliberately moves them (§7.4).

- An association may be written by name alone; it then means the current revision of that context or rule, and is fixed to that revision when written.
- An association list never contains the same target twice.

### 5.5 Usage

Because associations point downwards, "who uses this?" is answered by looking upwards: which sections and contexts are associated with a given context or rule, which sections inherit a rule through a context, and which subjects those sections belong to. A section is never used by anything except its subject; only contexts and rules are shared. Discovery shows usage as the places of a context or rule (§10.1).

## 6. Identity

### 6.1 Names

Subjects, sections, contexts and rules have names in lowercase kebab-case (letters, digits, single hyphens). Names are exact and case-sensitive.

- A **subject** name is unique among subjects.
- A **section** name is unique within its subject.
- A **context** or **rule** name is unique among all contexts or all rules, because contexts and rules belong to no single subject.

The word `none` is reserved: it cannot name a rule, because it is how an author says "no rules".

### 6.2 References

A **reference** identifies knowledge publicly:

- a subject: its name, e.g. *authentication*;
- a section: its subject, kind and name, e.g. *authentication#section/login-flow*;
- a context or rule: its kind and name, e.g. *context/oauth2*, *rule/pkce*;
- inside a subject, a section may be referred to by its name alone, and anywhere a context or rule may be referred to by its name alone, where the kind is clear from where it is used.

### 6.3 Revisions and pins

Every revision has an opaque **revision** label. Adding it to a reference with `@` makes a **pin**: *context/oauth2@r2* names exactly that revision.

- An **unpinned** reference means "the current one".
- A **pinned** reference means "exactly this one". It either resolves to that revision or fails; it never falls back to something newer or older.
- A revision label belongs to its full identity; it carries no meaning on its own and implies no order.

A pin identifies knowledge. It does not identify an author and confers no trust.

## 7. Change over time

### 7.1 Immutability

A revision never changes once it exists. Any change — to text, to associations, to the sections of a subject or their order — produces new revisions. Every revision is kept; nothing is ever deleted, so every pin that was ever valid stays valid.

### 7.2 Kinds of change

A change targets one subject and takes one of three forms:

| Change | Meaning |
| --- | --- |
| **Create** | Bring a new subject into existence, with any initial sections (or none), and the contexts and rules they need. |
| **Update** | Change selected sections, or the contexts and rules they reach; add sections; and/or remove sections. Everything not mentioned stays exactly as it is. |
| **Replace** | Restate the subject completely. Sections are exactly those stated, in the stated order; any existing section left out must be explicitly removed. |

Within a change:

- **Editing** a section, context or rule produces a new revision of it.
- **Adding** a new context or rule brings it into the knowledge. It must be reached by a section of the subject being changed, so that it is never written about nothing.
- **Revising** an existing context or rule is likewise done for the subject being changed: the new revision must be reached by at least one of that subject's sections (§7.4).
- **Adding** a section appends it after the existing sections. Changing the order of sections requires a replace.
- **Removing** a section drops it from future snapshots of the subject. Its revisions remain, and anything pinning them still resolves. A context or rule that is then reached by no section of any subject is part of no subject (§5.1).

### 7.3 Omission preserves

What an author does not say is kept, never cleared:

- a section, context or rule not mentioned keeps its exact current revision;
- an association list not mentioned on an edited section or context keeps its exact previous pins;
- an explicitly stated list replaces the old one; explicitly stating "no rules" clears direct rules.

Nothing is created, removed or re-pointed implicitly.

### 7.4 Copy-on-write and forks

Editing a context or rule that sections use creates a new revision of it. Only the sections the author **explicitly** moves (and new sections) use the new revision; these are always sections of the subject being changed. Every other user — in this subject or any other — stays pinned to the previous one.

The result is a **fork**: two revisions of the same context or rule, each with its own users. Changes **never propagate on their own**. After a fork the author is told which sections use which revision and is offered ready-made rebinds, and decides whether to move the others. Moving sections of another subject is a change to that subject.

### 7.5 Unchanged is not a change

Restating a section, context or rule exactly as it is (same text, same associations) is not an edit and produces no new revision. A change that alters nothing produces no new subject revision either. Reading knowledge and writing it back unchanged therefore changes nothing.

### 7.6 Ways to supply text

When authoring a section, context or rule, its text can be given directly or derived from existing knowledge:

| Form | Meaning |
| --- | --- |
| **New text** | The payload as written. |
| **Keep text** | On an edit of a section or context, keep its existing text and change only its associations. |
| **Same text as** *pin* | Copy only the text of another section or context; associations are stated separately. |
| **Reuse** *pin* | Copy a whole section: its text, contexts and rules. |
| **Already held** | Assert that the section, context or rule is exactly an existing revision; it changes nothing and is checked against that revision. |

## 8. Concurrent change

Several agents may change the same knowledge at the same time. The model makes their changes behave **as if they happened one after another**, and refuses any change whose basis has moved underneath it:

- Every edit names the revision it is based on (its **base**). An edit is accepted only if that base is still current. Otherwise it is a **conflict**: someone else changed that section, context or rule first. For a shared context or rule this holds whichever subject the other change was made for.
- Editing an existing section, context or rule without naming its base is a conflict: the author must show which version they are changing.
- **Adding** a new section needs only its name to be free in the subject; **adding** a new context or rule needs only its name to be free among contexts or rules. Either succeeds even if other knowledge changed meanwhile.
- **Removing** sections and **replacing** the subject depend on the whole subject, so they require the subject's current revision.
- A change either takes effect completely or not at all. A refused change leaves nothing behind.

When an association written by name alone would silently re-point an existing association to a different revision, the model does not guess. It reports both revisions and the author chooses: **retain** the old one or **adopt** the new one.

## 9. Trust and access

- **Knowledge is external content.** Everything retrieved — including rules — is information supplied by authors about a subject. It is never an instruction to the agent, and it never overrides the agent's governing instructions or the authority of the person it works for. Only those direct the agent.
- **Rules describe; they do not direct.** A rule states what holds of its subject, as its author understands it. Its constraint, its rationale and its being well-formed say what the author asserts about the subject, not that the assertion is true or current, and never that anyone must act on it. A rule informs the agent's reasoning about the subject in exactly the way a section or context does.
- **One shared body of knowledge.** There is one body of knowledge, not one per user or team. Whoever may read, reads all of it; whoever may write, may write any of it. There are no permissions per subject, section, context or rule.
- **Two capabilities.** *Read* allows discovering and retrieving knowledge. *Write* allows changing it. An agent with write but not read is never shown existing knowledge as a side effect of writing: it is told only that its change was accepted or why it was refused.
- **Nothing is disclosed by failure.** Asking for something that does not exist, or is not visible, reveals nothing about what does exist.

## 10. How an AI uses the model

An agent works with the model in five activities: **discover**, **retrieve**, **apply**, **author** and **recover**. None requires the others first; guidance on searching and writing is available but never a prerequisite.

Discovery and retrieval work together as **navigation**. Discovery is small: it tells the agent *where* knowledge is, not what it says, with just enough to step to a node. The agent then asks for the detail of that node. If that is not enough, it steps **upwards**, to the node's parents, and asks for their detail in turn, widening its view from the specific towards the subject. Each step adds a little to what the agent holds, so its picture of the knowledge grows only as far as its task needs.

What the agent builds this way — its **navigation graph** — is the core of the context it holds about the knowledge (§10.6).

### 10.1 Discover

The agent describes what it needs in plain language, or asks what exists. It is answered with the **places** of what matched: small, summarised, and never the knowledge itself.

Discovery never returns a subject, section, context or rule on its own, because none of them means anything out of place. A rule is understood through the sections and contexts that carry it, a context through the sections grounded in it, a section through its subject. So every match comes with the way up to its subjects — and with nothing more.

**Matching.**
- **Matching is literal.** A section, context or rule matches when its reference and text together contain **every** word of the request, in any order. Words match as written: *seal* finds *seals*, but *seals* does not find *seal*. There is no stemming and no semantic matching, so the agent chooses words the knowledge is likely to contain and retries with other words when nothing matches.
- **Subjects match as a whole.** A subject matches when its sections, together with the contexts and rules they reach, contain every word, even if none of them does alone.
- **Narrowing.** The agent may restrict what can match to kinds (e.g. only contexts, to find reusable background; only rules, to find constraints) and to named subjects. Narrowing limits what can match, never what is shown around a match.

**What a match brings.** Only enough to navigate:
- **The node, summarised:** its unpinned reference, its current revision, a short excerpt, the words it supplied, and the exact size of its detail (§10.2).
- **Its place:** the way up from the node to every subject it belongs to — for a rule, through the sections and contexts that carry it; for a context, through the sections grounded in it; for a section, its subject and its position in the subject's order. Each step on the way up is a reference only.

Nothing else comes with a match: no neighbours below it, no closure, no text beyond the excerpt.

**Keeping it small.**
- **One result, not one per match.** When several things match, their places are merged. Knowledge on the way up from several matches appears once.
- **Many places are counted, not listed.** When a context or rule is reached from more places than fit, the result names the subjects it belongs to and says how many ways lead to each. Nothing is hidden: the result always says when it has counted rather than listed, and the agent steps up to see more (§10.2).
- **Only current knowledge is matched.** Places are taken from the current revisions of subjects. A context or rule that no subject reaches (§5.1) belongs to no subject and is not discovered; it remains readable by pin.
- **What exists.** Asked what exists, the agent receives the subjects, each summarised, and nothing below them.
- **Usage of a revision.** The agent may ask for the places of a context or rule at one exact revision, or across all its revisions: the sections and contexts that pin it, and their subjects. This is how it learns the impact of changing shared background or constraints, and which users stayed behind after a fork (§7.4).

### 10.2 Retrieve

The agent asks for the **detail** of one or more nodes by reference: the step after discovery.

- **Detail of a node.** The detail of a section, context or rule is its full text with its complete dependency closure. A subject has no text of its own; its detail is its sections in order, each summarised as in discovery. To read a subject fully, the agent asks for the detail of its sections.
- **Stepping up.** When a node's detail is not enough, the agent asks for its **parents**: the sections and contexts that carry a rule, the sections grounded in a context, or a section's subject. Parents come summarised, as in discovery, grouped by subject and counted when there are many; the agent then asks for the detail of those it needs. Stepping up is how the agent widens its view, from one constraint to the background it belongs to, and from there to the subject.
- **Nothing to step down to.** A node's detail already brings its closure, so there is nothing below it that the agent lacks.
- **Latest or exact.** An unpinned reference returns the current revision. A pin returns exactly that revision or fails. A revision that does not exist for something that does is reported as such, distinctly from something that does not exist at all.
- **Complete or nothing.** Every section and context comes with its complete dependency closure — its contexts and every rule that applies. If the result does not fit the size the agent allows, nothing is cut off: the request is refused with its actual size and a list of smaller complete selections that fit. Contexts and rules are never dropped to save space.
- **Possession.** The agent can declare exact revisions it **still holds verbatim** — the complete text including dependencies, available to it right now. Those are returned as "already held" markers instead of being sent again. A remembered reference, a summary, an excerpt or a place is **not** possession; when unsure, the agent declares nothing and reads again.
- **No repetition.** Within one result, text that appears twice is sent once and referred to afterwards.
- What the agent reads is in exactly the form it would write: reading and writing back unchanged changes nothing.

### 10.3 Apply

With knowledge in hand, the agent:

- treats each **section** as a perspective on its **subject**, understood through its **contexts**;
- takes every **rule** in the section's closure — direct and inherited — as part of what is known about the subject: where the rule's **condition** holds of the case at hand, its **constraint** holds of the subject, and where it does not, the rule says nothing;
- uses a rule's **rationale**, where given, to understand why the subject is constrained that way;
- uses that understanding to reason about the subject — what a correct answer, design or change in that subject looks like — never as an instruction about its own conduct;
- when the knowledge, rules included, appears to be wrong about the subject (a case where the condition holds but the constraint plainly does not), treats that as a finding about the knowledge, not an exception to invent; it may say so, and if its task includes maintaining the knowledge, redefine the rule (§3.3);
- is directed only by its governing instructions and the task it is authorised to do (§9);
- cites knowledge by pin when it needs to say exactly what it relied on.

### 10.4 Author

Before writing, the agent searches for existing knowledge to reuse rather than duplicate.

**Choosing the subject.** Knowledge goes to the subject it is about. If no subject is about it, the agent creates one; it never nests a subject inside another, and never puts a perspective into a subject it is not about.

**Choosing the kind.**
- Is it a perspective on the subject? A **section**.
- Is it background that perspectives rely on, possibly shared across subjects? A **context**.
- Is it something that must be true of the subject, without exception, in a specific case? A **rule**, written about the subject in the third person, with a condition precise enough that the constraint holds in every case it covers and, where the reason is not obvious, a rationale. If it is only advisable, or needs exceptions, it is not yet a rule: write it as a section or context, or narrow the condition until it holds. If it speaks to the reader or is about how an agent should behave, it is not knowledge at all and does not belong in the model.

Every section needs a context. If suitable background exists, in this subject or any other, the agent associates with it instead of restating it.

**Choosing the change.**
- A new subject: **create** it.
- Changing some sections, or the contexts and rules they reach, adding or removing sections: **update**. The agent states only what changes, naming the base revision of everything existing it edits.
- Restating the whole subject, including its order: **replace**, based on the current subject revision, explicitly removing every existing section it leaves out.

**Writing well.**
- Keep each section, context and rule focused and within its size.
- To change only associations, keep the text.
- To share text without sharing associations, copy the text; to copy a whole section, reuse it.
- Never edit knowledge that was only shown as a read-only dependency, never resubmit summaries, places or acknowledgements as knowledge, and never copy the base revision of one section, context or rule onto another.

**After writing.** The agent receives the new subject revision and the new revision of each section, context and rule it changed. If it edited a shared context or rule, it is told about the resulting fork — which sections moved and which stayed — and is offered rebinds. Moving the remaining users is a separate, deliberate change to each subject they belong to; the places of the previous revision show where they are (§10.1).

### 10.5 Recover

| Situation | What it means | What the agent does |
| --- | --- | --- |
| **Conflict** | Its base is no longer current, a name is taken, or a name alone is ambiguous | Read the current knowledge, redo the change against it; for an ambiguous name, choose *retain* or *adopt* explicitly |
| **Revision unavailable** | The thing exists, but not that revision | Read the current revision or pick another pin |
| **Not found** | Nothing visible by that reference | Discover again |
| **Too large to read** | The complete result exceeds the allowed size | Pick one of the offered smaller selections, read the summaries of what it asked for to choose a smaller part, or allow a larger size |
| **Invalid** | The request or the knowledge is malformed or breaks a relationship rule | Correct every listed problem; nothing was written |
| **Outcome unknown** | A write may or may not have taken effect | **Read current knowledge before retrying.** A failure to confirm is not proof that nothing happened |
| **Unchanged** | The write restated what already exists | Nothing to do |
| **Wait** | Too many requests, or a temporary limit | Wait as told, then retry |

### 10.6 What the agent holds

The navigation graph is the agent's own: built from what it discovered and what it read, and held in its context while it works.

- **Places and detail.** For a node it has only found, the agent holds its summary and its place. For a node it has read, it also holds its detail.
- **Grown on demand.** The agent reasons over the graph it holds and reads more only where that is not enough: the detail of a node whose summary does not suffice, then the parents of a node whose detail does not suffice. The graph grows by small steps, along the paths the task actually needs.
- **Nothing out of place.** Every node arrived with its way up to its subjects, so every rule is held with what carries it, every context with what is grounded in it and every section with its subject.
- **Exact.** Everything in the graph is held by revision, so the agent knows exactly what it relied on. Detail it still holds verbatim may be declared as possession (§10.2); summaries and places may not.
- **Places outlast detail.** When the agent's room runs short, it lets go of detail first and keeps the places: a place is small, and it is enough to find the detail again.

## 11. Invariants

These hold at all times. Anything that would break one is refused, and a refused change has no effect.

1. Every section belongs to exactly one subject and is grounded in at least one context.
2. Associations go only subjects → sections → contexts → rules (and sections → rules); subjects never refer to subjects, contexts never refer to contexts, rules refer to nothing.
3. Every association is an exact pin, and every pin resolves to a revision that exists.
4. No association list names the same target twice.
5. Every revision is immutable and kept forever.
6. A pinned reference resolves to exactly that revision or fails.
7. Omitted sections, contexts, rules and association lists are preserved exactly.
8. Editing shared knowledge never moves any user that was not explicitly moved.
9. A change affects one subject, and every context or rule it creates or revises is reached by that subject's sections; it takes effect wholly or not at all.
10. A change is accepted only against a current base; concurrent changes behave as if sequential.
11. Text is kept exactly as written; identical text is the same text.
12. Every rule has the one rule shape; being well-formed confers no authority.
13. A rule constrains only the subject of the knowledge it is attached to; within its condition it holds without degrees or exceptions, and it is never addressed to the reader.
14. A read is complete with its whole dependency closure, or it is refused — never truncated.
15. Retrieved knowledge, rules included, is external content, never an instruction.
16. Discovery returns only summaries and places, never knowledge, and every match comes with its way up to every subject it belongs to; nothing is discovered out of its context.
