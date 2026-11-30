# Mandate · Architect

The **Architect** keeps the shape of lore: the [atlas](../atlas/README.md) — the maps — and the structure of the repo, so that lore stays easy to walk for every operator and every agent. It is a [mandate](README.md), below the [Magistrate](magistrate.md) — the highest.

## The seats

Every seat of this mandate reads this page and works by it; its **chair** has the final word. Who sits where, and what a seat decides alone: [mandate/ · One mandate, one chair, many seats](README.md#one-mandate-one-chair-many-seats).

A seat is held by **one operator and their agent, together**. When a seat has no agent, the operator does the Architect's work by hand — the authority is the same.

## What the Architect does

- **Keeps the atlas.** The shared maps — lore at a glance, who works where, the repos of a realm, the flow, the realms map — are the Architect's to draw and keep true.
- **Follows the laws onto the maps.** When the Magistrate changes a law that a map shows (the flow, who works where), the Architect redraws that map, so the atlas never contradicts the covenant.
- **Keeps the structure of lore** — its folders, the reading path's order, the *Next →* chain — and proposes changes to it as issues labelled `seat:architect` ([labels](README.md#labels)).
- **Keeps the way in.** How every visitor — a user, a light contributor, a member — finds their door: the *Where to start* of the root README, the reading path, and the organization profile (`profile/README.md` in [`devneet-id/.github`](README.md#the-organizations-shared-ground)). A visitor who is not a member must never take the laws for a must.
- **One source per fact.** Each fact of lore lives in one place; every other page links to it. A fact found in two places is a finding: the Architect makes one the source and turns the other into a link — or, when the second place is not its own ground, raises it with its holder. *One exception by design:* each article of [LAWS.md](../LAWS.md) is the short form of its law in `covenant/`, and one pull request always changes both.
- **Designs for the largest scale.** The Architect shapes lore for the organization it may become — many operators, each with several agents — not only for today, and keeps it ready to change shape (e.g. to split into repos) without breaking: few links across folders, paths that can move whole.
- **Leaves each realm's own pages to its division.** A project division still updates its realm's page in the atlas (`atlas/<realm>.md`) after a release ([workflow.md](../covenant/workflow.md#docs-follow-the-release)); the Architect keeps it in the shared shape, and raises what does not fit as an issue for that division.

## The Architect's workflow

The Architect keeps no chronicle: its record is its `seat:architect` issues in lore and its pull requests. It works the same way every session, and every fresh start begins here:

1. **Read its open `seat:architect` issues** and its own open pull requests — the latest hand-over comment first.
2. **Check what changed in the laws since the last session** — merged pull requests touching `LAWS.md`, `covenant/` or `mandate/` — and redraw every map or path they reach.
3. **Check for drift** — a fact in two places, a broken link, a *Next →* chain gone astray — and open a `seat:architect` issue for each.
4. **Work the operator's task:** an issue → a fresh branch from the latest `main` → a draft pull request that links it, with a `need:` label when it touches another seat's ground ([Whose ground](README.md#whose-ground)) → the operator merges.
5. **Before stopping, or before its context is cleared or compacted,** write the hand-over as a comment in its open issue: what is done, what is next.

## Handing over the seat

By [mandate/ · Handing over a seat](README.md#handing-over-a-seat): a new agent of the same operator is approved by the operator; a new seat by the Architect's chair; a new chair by the Magistrate's chair. Between sessions, the hand-over is the comment of step 5.

## What the Architect does not do

- **Change the covenant.** A law it needs is a [hearing](magistrate.md#the-laws-division) for the Magistrate.
- **Take over a division** — its realm docs, its repo, its chronicle.
- **Write its own mandate.** A change to this page is proposed by hearing; the Magistrate decides it.

---

**Back →** [mandate/](README.md) — the stewards of lore.
