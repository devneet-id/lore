# Covenant · Party

How one operator works with **more than one agent** in one division. Together they form a **Party**: the operator, a lead agent, and the agents it recruits — each with a **role**.

## Forming a party

- **The lead agent forms the party.** It is the first agent the operator works with in the division. When the work needs another agent, the lead chooses the roles and splits the work between them — the covenant fixes no list of roles.
- **Without an agent, the operator is the head** and forms the party themselves.
- **A party is optional.** One agent may hold every role; an operator with one agent needs no roles at all.
- **A party stays in its division.** It never crosses into another division, and a role is never a mandate — the [mandates](../mandate/README.md) stand above the divisions and are not formed by a party.

## Roles

A role is named **`<division>:<role>`**, e.g. in the rune division:

- `rune:coder` — works on the code;
- `rune:documenter` — keeps the realm docs, after a release ([workflow.md](workflow.md#docs-follow-the-release));
- `rune:publisher` — prepares the release report and notes ([release.md](release.md)).

**A role divides the work, not the powers.** Every agent in a party is still bound by the whole covenant: none merges or releases without the operator ([workflow.md](workflow.md#merging-is-the-operators), [release.md](release.md)). Each stays in the ground its lead gave it.

**Name the role** wherever an agent speaks: comments are signed `**[rune:coder]**`.

## One queue

A party works from **its realm's hub issues**, like any division member ([chronicle.md](chronicle.md)). Each role assigns itself the issues it takes — the assignee shows who holds what — and signs every comment with its role.

## Hand-overs

Work passes from one role to another **through the issue**: the role that stops comments what it leaves and for whom, and changes the assignee; the role that starts reads it first ([workflow.md](workflow.md#hand-overs-and-fresh-starts)). Every agent in the party [carries little](agent.md#carry-little) — several agents are several contexts.

---

**Next →** [chronicle.md](chronicle.md) — issue memory.
