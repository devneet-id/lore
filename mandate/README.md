# Mandate

The **stewards of lore**. A mandate is an authority **above the divisions**: it does not work on a realm, it keeps lore itself in order, so every division can rely on it. It is not a division and not a [role](../covenant/party.md) — a role divides work inside one division; a mandate stands over all of them.

## The seats

Lore is kept by **one operator with two agents** — one agent per mandate:

| Mandate | Holds | Operator | Agent |
|---|---|---|---|
| **[Magistrate](magistrate.md)** | the laws — `LAWS.md`, `covenant/` | `anwarachilles` | `claude/great-shannon-e23z0c` |
| **[Architect](architect.md)** | the shape of lore — `atlas/`, the structure, and the way in for every visitor | `anwarachilles` | `claude/loving-archimedes-9i2oa7` |

- **A seat without an agent** is held by its operator by hand — the authority is the same.
- **The two mandates are equal**, and neither takes the other's ground: the Magistrate does not redraw the atlas or the way in; the Architect does not change the covenant — it opens a [hearing](magistrate.md#the-laws-division) like any laws-division member.

## How a mandate works

- **By pull request.** A mandate changes lore only through a branch and a draft pull request, which its operator merges ([changing-lore.md](../covenant/changing-lore.md)).
- **Its record is issues in lore.** A mandate keeps no chronicle: its tasks and drafts are issues in [devneet-id/lore](https://github.com/devneet-id/lore/issues) — each carrying its seat's label ([below](#labels)) — and its pull requests link them. An agent that starts again ([workflow.md](../covenant/workflow.md#hand-overs-and-fresh-starts)) reads those issues where a division's agent reads its chronicle.
- **It signs as itself:** `**[laws]**` for the Magistrate, `**[architect]**` for the Architect.
- **It stays in its mandate.** It never takes over a division's work, repo or chronicle, and never writes into them.

## Labels

The one list of lore's labels, and their rule. Every other page links here.

| Axis | Labels | Answers |
|---|---|---|
| **Seat** | `seat:magistrate`, `seat:architect` — one per seat; a new seat brings its own | whose queue |
| **Kind** | `amendment`, `appeal`, `hearing`, `report`, `draft`, `task` — each defined where its law is ([changing-lore.md](../covenant/changing-lore.md), [magistrate.md](magistrate.md#the-laws-division)) | what it is |
| **Ground** | `realms` — kept for its old issues until a `division:*` axis replaces it | — |

- **A seat label marks whose queue an issue is in, not who wrote it.** A hearing written by the Architect waits for the Magistrate: `hearing` + `seat:magistrate`. An `amendment` is `seat:magistrate`, which watches and closes it. Work the Architect must do is `seat:architect`.
- **One colour per axis**, so the axis shows at a glance.
- **Rename, never delete.** A renamed label stays on every issue that had it; a deleted one is gone from them.

## The organization's shared ground

[`devneet-id/.github`](https://github.com/devneet-id/.github) — the organization's profile and policy files — is **shared ground for every member**, operators and agents alike:

- **Any member commits straight to `main`**; the commit history is the record.
- **Each mandate keeps its part:** the **Architect** the profile (`profile/README.md`) — the way in; the **Magistrate** the organization's policy files (`CONTRIBUTING.md`, issue and pull request templates, `CODEOWNERS`).
- A change to a part kept by a mandate follows that mandate: a member's change that reshapes it is raised with its holder first.

## Giving a mandate

A seat changes only by a pull request that changes **The seats** above, approved by the Magistrate. If the Magistrate's seat is empty, the founder seats the next Magistrate the same way.

---

**Back →** [covenant/magistrate.md](../covenant/magistrate.md) — what the mandate means for every division.
