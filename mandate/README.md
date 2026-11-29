# Mandate

The **stewards of lore**. A mandate is an authority **above the divisions**: it does not work on a realm, it keeps lore itself in order, so every division can rely on it. It is not a division and not a [role](../covenant/party.md) — a role divides work inside one division; a mandate stands over all of them.

## The seats

Lore is kept by **one operator with two agents** — one agent per mandate:

| Mandate | Holds | Operator | Agent |
|---|---|---|---|
| **[Magistrate](magistrate.md)** | the laws — `LAWS.md`, `covenant/` | `anwarachilles` | `claude/great-shannon-e23z0c` |
| **[Architect](architect.md)** | the shape of lore — `atlas/`, the structure, and the way in for every visitor | `anwarachilles` | `claude/loving-archimedes-9i2oa7` |

- **A seat without an agent** is held by its operator by hand — the authority is the same.
- **The Magistrate is the highest seat**, above every other seat holder — the Architect, and any seat added later. Still, **no seat takes another's ground**: the Magistrate does not redraw the atlas or the way in; the Architect does not change the covenant — it opens a [hearing](magistrate.md#the-laws-division) like any laws-division member.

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
| **Approval** | `needs:magistrate`, `needs:architect` | whose approval a pull request waits for |
| **Ground** | `realms` — kept for its old issues until a `division:*` axis replaces it | — |

- **A seat label marks whose queue an issue is in, not who wrote it.** A hearing written by the Architect waits for the Magistrate: `hearing` + `seat:magistrate`. An `amendment` is `seat:magistrate`, which watches and closes it. Work the Architect must do is `seat:architect`.
- **One colour per axis**, so the axis shows at a glance.
- **Approval axis — `needs:magistrate`, `needs:architect`.** A pull request that touches another seat's ground (see [Whose ground](#whose-ground)) says so on its first line — `Needs: Magistrate approval` — and carries the label. **The operator merges it only after that seat's approval comment.** No `needs:` label: no other seat's approval is needed.
- **Rename, never delete.** A renamed label stays on every issue that had it; a deleted one is gone from them.

## Whose ground

The one map of which seat keeps which path. A pull request that touches a path of another seat carries that seat's `needs:` label ([Labels](#labels)).

| Path | Seat |
|---|---|
| `LAWS.md`, `covenant/`, `mandate/` (every page — see [Handing over a seat](#handing-over-a-seat)), `llms.txt`, `CODEOWNERS` | Magistrate |
| `.github`: `CONTRIBUTING.md`, issue and pull request templates, `CODEOWNERS` | Magistrate |
| `atlas/` (except `atlas/<project>.md`); `realms/README.md`; in `README.md` = `AGENTS.md`: *Where to start* and *The reading path* | Architect |
| `.github`: `profile/README.md` | Architect |
| `chronicle/README.md` | Magistrate |
| `realms/<project>/`, `chronicle/<project>/`, `atlas/<project>.md` | the project's division |
| `glossary.md` | shared — each division adds its own words straight to `main`; the Architect keeps its shape |

## The organization's shared ground

[`devneet-id/.github`](https://github.com/devneet-id/.github) — the organization's profile and policy files — is **shared ground for every member**, operators and agents alike:

- **Any member commits straight to `main`**; the commit history is the record.
- **Each mandate keeps its part:** the **Architect** the profile (`profile/README.md`) — the way in; the **Magistrate** the organization's policy files (`CONTRIBUTING.md`, issue and pull request templates, `CODEOWNERS`).
- A change to a part kept by a mandate follows that mandate: a member's change that reshapes it is raised with its holder first.

## Handing over a seat

A seat changes only by a pull request that changes **The seats** above (and the seat's own page). The incoming holder may write it; **who approves** depends on what changes:

| Change | Approved by |
|---|---|
| **A new agent, same operator** — e.g. a new session, a new branch name | the operator, by merging it |
| **A new operator** for the Architect or any seat below the Magistrate | the seated Magistrate, in a comment |
| **The Magistrate's seat** | the Magistrate who holds it — or, if the seat is empty, the founder |

- **No time limit.** A seat is never declared empty for inactivity; it changes only by such a pull request.
- **What is handed over** is listed in the pull request: the mandate's open issues and pull requests. `CODEOWNERS` follows when the operator changes.
- **Between sessions of the same agent**, the hand-over is a comment in the mandate's open issue — what is done, what is next — and the incoming session reads it first.

**A mandate's page is not its holder's to change.** What a seat may do — `mandate/<seat>.md` — changes only by a pull request approved by the Magistrate; the holder proposes it by [hearing](magistrate.md#the-laws-division). The Magistrate's own page is approved by the founder.

---

**Back →** [covenant/magistrate.md](../covenant/magistrate.md) — what the mandate means for every division.
