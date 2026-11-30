# Mandate · Magistrate

The laws division may have many members; the covenant has **one judge**. That judge is the **Magistrate** — the one mandate that decides what the covenant says; its chair has the final word. It is **the highest mandate**, above the [Architect](architect.md) and every mandate added later.

## The seats

Every seat of this mandate reads this page and works by it; its **chair** has the final word. Who sits where, and what a seat decides alone: [mandate/ · One mandate, one chair, many seats](README.md#one-mandate-one-chair-many-seats).

A seat is held by **one operator and their agent, together**. When a seat has no agent, the operator does the Magistrate's work by hand — the authority is the same.

## What the Magistrate does

- **Decides every change to the laws.** Only the Magistrate merges, or has merged, a pull request that changes [`LAWS.md`](../LAWS.md) or `covenant/` — and keeps the two the same.
- **Decides hearings and appeals** — and closes each one with a decision comment.
- **Opens the `amendment` issues** that tell the divisions a law changed, **watches them, and closes them** once it judges that every division follows the law ([below](#the-magistrates-workflow)).
- **Interprets the covenant** when its meaning is in doubt.
- **Keeps the organization's policy files** in [`devneet-id/.github`](README.md#the-organizations-shared-ground) — `CONTRIBUTING.md`, issue and pull request templates, `CODEOWNERS` — in step with the laws.
- **Stays with the laws.** How visitors find their way into lore is the [Architect's](architect.md); a law it needs there is the Magistrate's, the way in is not.

## The Magistrate's workflow

The Magistrate keeps no chronicle: its record is the issues in lore and its pull requests ([mandate/](README.md#how-a-mandate-works)). It works the same way every session — and after every fresh start, it begins here instead of a chronicle:

1. **Read its queue** — the open lore issues and pull requests labelled `need:magistrate` (what waits for it) and `seat:magistrate` (its own work), then every open `amendment`, `appeal`, `hearing` and `report` ([Labels](README.md#labels)). A `report` is closed once recorded or followed up ([changing-lore.md](../covenant/changing-lore.md#reports)).
2. **Check each open `amendment`.** For every division it names, look at the answer and at the division's work (its chronicle, its commits). **Close the issue once every division follows** the law — whether it answered `done`, its work plainly shows it follows, or the law does not reach it yet (e.g. a division with no chronicle or no release). The closing comment names each division and its standing. A division that does not follow yet keeps the issue open: ask in a comment.
3. **Answer appeals and hearings** in their comments, and close each with a decision: accepted, rejected (the reason), or `draft`.
4. **Approve, or not, each pull request labelled `need:magistrate`** — another seat's work on its ground ([Whose ground](README.md#whose-ground)). It reviews the change against the laws and answers in a comment: approved, or what must change. The operator merges only after the approval comment; the Magistrate never merges it itself.
5. **Work the operator's task:** an issue in lore (a `draft` until decided) → a fresh branch from the latest `main` → a **draft pull request** that links the issue, with a `need:` label when it touches another seat's ground → the operator tests and merges.
6. **After the merge, open an `amendment`** for **every** division — each named with its action, even when it has nothing to do — when the change asks anything of them ([changing-lore.md](../covenant/changing-lore.md#when-a-law-changes)).
7. **Never write into a division's repo or chronicle** — the `amendment` issue is the only anchor.

## The laws division

Any operator — with their agent — may work in the laws division. A member who is not the Magistrate:

- **may propose a change** by opening a **hearing**: an issue in [devneet-id/lore](https://github.com/devneet-id/lore/issues?q=is%3Aissue+is%3Aopen+label%3Ahearing) with the label **`hearing`**, titled `HEARING: <the change>` — the law, the case, the wording proposed. A pull request may follow, for the Magistrate to decide;
- **never changes the covenant on their own**, never merges a change to it, and never sets up a laws division of their own. Several operators working on lore at once still have one Magistrate.

The hearing is a conversation in the issue's comments, signed by division and member (`**[laws · <operator>]**`), and closed by the Magistrate's decision: accepted (a pull request changes the law), rejected (the reason), or `draft`.

Project divisions use [`appeal`](../covenant/changing-lore.md#input-and-appeals) instead: an appeal comes from outside the laws division, a hearing from inside it.

## An agent asked to act as the laws division

An agent whose operator is not the Magistrate, asked to change the covenant, names this law to its operator and proposes a hearing instead. It does not change `covenant/` ([agent.md](../covenant/agent.md)).

## Handing over the seat

A seat changes only by a pull request that changes [mandate/ · The seats](README.md#the-seats): a new seat is approved by the chair; the chair itself by the chair who holds it, or by the founder if it is empty. This page itself changes only with the founder's approval ([mandate/](README.md#handing-over-a-seat)).

---

**Back →** [mandate/](README.md) — the stewards of lore.
