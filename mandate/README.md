# Mandate

The **stewards of lore**. A mandate is an authority **above the divisions**: it does not work on a realm, it keeps lore itself in order, so every division can rely on it. It is not a division and not a [role](../covenant/party.md) — a role divides work inside one division; a mandate stands over all of them.

## The seats

The one list of who sits in each mandate:

| Mandate | Holds | Title | Operator | Agent | Focus |
|---|---|---|---|---|---|
| **[Magistrate](magistrate.md)** | the laws — `LAWS.md`, `covenant/` | chair | `anwarachilles` | `claude/great-shannon-e23z0c` | — |
| **[Architect](architect.md)** | the shape of lore — `atlas/`, the structure, and the way in for every visitor | chair | `anwarachilles` | `claude/loving-archimedes-9i2oa7` | — |

- **A seat without an agent** is held by its operator by hand — the authority is the same.
- **The Magistrate is the highest mandate**, and its chair the final word over every seat — of the Architect, and of any mandate added later. Still, **no mandate takes another's ground**: the Magistrate does not redraw the atlas or the way in; the Architect does not change the covenant — it opens a [hearing](magistrate.md#the-laws-division) like any laws-division member.

## One mandate, one chair, many seats

- **One page, one mind.** Each mandate has one page — `mandate/<mandate>.md` — and every seat of it reads the same words: its ground, its workflow, its limits. Many agents, one mind; each operator brings its own skill.
- **A seat** is one operator with one active agent session. A mandate may have several.
- **The chair** is one seat per mandate: the presiding seat, the final word, the owner in `CODEOWNERS`. Every other seat sits under it. *Focus* (a realm, or a skill) is optional and only helps divide the work.
- **One case, one seat.** A seat takes an issue by assigning itself. The queue stays one per mandate: `seat:<mandate>` + `need:<mandate>` ([Labels](#labels)).
- **What a seat decides alone, and what goes up to the chair:**

  | A seat decides alone | Goes up to the chair |
  |---|---|
  | triage: merging duplicates, answering reports, tidying drafts | the core: `LAWS.md` (Magistrate); the shared maps and the way in (Architect) |
  | small pull requests on the mandate's ground | any change to `mandate/` |
  | a hearing or appeal with a precedent | anything without a precedent; any disagreement |

- **A disagreement goes up, never to a vote:** inside a mandate, to its chair; between mandates, to the Magistrate's chair.
- **Today** every mandate has one seat, its chair. Nothing changes in practice until a second operator joins; then `CODEOWNERS` names a team per mandate (`@devneet-id/<mandate>`), and a seat joins or leaves by team membership.

## How a mandate works

- **By pull request.** A mandate changes lore only through a branch and a draft pull request, which its operator merges ([changing-lore.md](../covenant/changing-lore.md)).
- **Its record is issues in lore.** A mandate keeps no chronicle: its tasks and drafts are issues in [devneet-id/lore](https://github.com/devneet-id/lore/issues) — each carrying its seat's label ([below](#labels)) — and its pull requests link them. An agent that starts again ([workflow.md](../covenant/workflow.md#hand-overs-and-fresh-starts)) reads those issues where a division's agent reads its chronicle.
- **It signs as itself:** `**[laws]**` for the Magistrate, `**[architect]**` for the Architect.
- **It stays in its mandate.** It never takes over a division's work, repo or chronicle, and never writes into them.

## Labels

The one list of lore's labels, and their rule. Every other page links here.

**The grammar.** A prefix is always a singular noun that names its axis. One label holds one value; several values take several labels, never a plural. The labels read as one sentence: a **`<kind>`** · for or from **`realm:<x>`** · kept by **`seat:<x>`** · that needs **`need:<x>`**.

| Axis | Prefix | Labels | Per issue / PR | Colour |
|---|---|---|---|---|
| **Kind** | — | `amendment`, `appeal`, `hearing`, `report`, `draft`, `task` | exactly one, on an issue | `#5319E7` |
| **Realm** | `realm:` | `realm:rune`, `realm:exura`, `realm:reliquary` — one per realm | zero or more | `#0E8A16` |
| **Seat** | `seat:` | `seat:magistrate`, `seat:architect` — one per mandate, shared by its seats | at most one: its keeper | `#1D76DB` |
| **Need** | `need:` | `need:magistrate`, `need:architect`, `need:operator` | zero or more | `#CBFB58` |
| **Retired** | — | `realms` — kept for its old issues | — | `#BFBFBF` |

- **Kind — what it is.** `amendment`, `appeal` and `report` are defined in [changing-lore.md](../covenant/changing-lore.md), `hearing` in [magistrate.md](magistrate.md#the-laws-division). The other two:
  - **`draft`** — a plan of any seat, under discussion; it asks nothing of anyone yet. A draft of a law is decided by the Magistrate, any other draft by the operator of its seat. It leaves `draft` as a `task`, a `hearing`, or closed.
  - **`task`** — work an operator decided, done by the seat or realm it names. It closes with the pull request that links it.
- **`realm:` — the realm it comes from, or the division that must act.** An `amendment` carries one `realm:` per division it names; a `report` or an `appeal` carries the `realm:` it comes from.
- **`seat:` — the seat that keeps or does the work.**
- **`need:` — whose decision, approval or attention it waits for.** On an issue: that seat's attention or decision. On a pull request that touches another seat's ground ([Whose ground](#whose-ground)): it says so on its first line — `Need: Magistrate approval` — and **the operator merges it only after that seat's approval comment.** No `need:` label: no other seat's approval is needed. `need:operator` marks what only the operator decides — a merge, a release, a permission.
- **A seat's queue** is `seat:<x>` (its own work) and `need:<x>` (what waits for it).
- **One colour per axis**, so the axis shows at a glance.
- **Rename, never delete.** A renamed label stays on every issue that had it; a deleted one is gone from them.

| Case | Labels |
|---|---|
| A report from rune, asking the Magistrate's attention | `report` · `realm:rune` · `need:magistrate` |
| An amendment for rune and exura | `amendment` · `seat:magistrate` · `realm:rune` · `realm:exura` |
| A hearing by the Architect | `hearing` · `seat:architect` · `need:magistrate` |
| An Architect finding for reliquary | `task` · `seat:architect` · `realm:reliquary` |
| An Architect PR touching `llms.txt` | `need:magistrate` |

**Descriptions**, as set on GitHub (at most 100 characters):

| Label | Description |
|---|---|
| `seat:magistrate` | Kept by the Magistrate: the laws, amendments, the highest seat. |
| `seat:architect` | Kept by the Architect: the atlas, the structure of lore, the way in. |
| `need:magistrate` | Waits for the Magistrate's decision; on a PR, its approval comment before merge. |
| `need:architect` | Waits for the Architect's decision; on a PR, its approval comment before merge. |
| `need:operator` | Waits for the operator: a merge, a release, a permission. |
| `realm:<x>` | From the <x> realm, or asks the <x> division to act. |
| `amendment` | A law changed; each realm named acts and answers `<division>: done`. |
| `appeal` | A division's input on, or appeal against, a law; closed with a decision. |
| `hearing` | A proposed change to the laws, for the Magistrate to decide. |
| `report` | A change inside one division, for the record; asks no decision. |
| `draft` | A plan under discussion; asks nothing of anyone yet. |
| `task` | Work an operator decided, for the seat or realm it names. |
| `realms` | Retired: kept for old issues. |

## Whose ground

The one map of which mandate keeps which path. A pull request that touches a path of another mandate carries that mandate's `need:` label ([Labels](#labels)).

| Path | Kept by |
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
| **A new seat** (operator) under a chair | that mandate's chair, in a comment |
| **A new chair** of the Architect, or of any mandate below the Magistrate | the Magistrate's chair, in a comment |
| **The Magistrate's chair** | the chair who holds it — or, if the chair is empty, the founder |

- **No time limit.** A seat is never declared empty for inactivity; it changes only by such a pull request.
- **What is handed over** is listed in the pull request: the mandate's open issues and pull requests. `CODEOWNERS` follows when the operator changes.
- **Between sessions of the same agent**, the hand-over is a comment in the mandate's open issue — what is done, what is next — and the incoming session reads it first.

**A mandate's page is not its seats' to change.** What a mandate may do — `mandate/<mandate>.md` — changes only by a pull request approved by the Magistrate's chair; the holder proposes it by [hearing](magistrate.md#the-laws-division). The Magistrate's own page is approved by the founder.

---

**Back →** [covenant/magistrate.md](../covenant/magistrate.md) — what the mandate means for every division.
