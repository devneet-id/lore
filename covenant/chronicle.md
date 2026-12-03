# Covenant · Issue memory

How a project division remembers its work. **Since 2026-12 its memory is issues**, in its realm's hub repo ([#101](https://github.com/devneet-id/lore/issues/101)). The chronicle the divisions kept in lore until then — [chronicle/](../chronicle/README.md) — is a **read-only archive**. The laws division and the mandates keep their record as issues in [devneet-id/lore](https://github.com/devneet-id/lore/issues) ([changing-lore.md](changing-lore.md)).

> **A bridge, until the laws are rewritten (2027).** Wherever the covenant still says *chronicle* or *chronicle entry* for a project division, read: **a comment on the issue in work**.

## Where the memory lives

- **One realm, one hub.** Each realm keeps its issues in its **hub repo**: `rune`; `exura` (for its packages too); `reliquary` (for its relics too). Its README says so.
- **Branch repos** — a realm's packages or relics — keep code and pull requests; a pull request there links the hub issue (`devneet-id/exura#12`).
- **Labels** follow lore's grammar ([mandate/ · Labels](../mandate/README.md#labels)), without `realm:` — the repo is the realm. A label `repo:<name>` names a package. Each division sets its own.

## The line of work

**draft → task → pull request → merge.**

- **`draft`** — a plan under discussion; the operator decides it. **Search the open drafts before opening a new one.**
- **`task`** — work the operator decided. Whoever takes it **assigns itself**: the assignee shows who holds what.
- **The pull request** links its task; the operator merges ([workflow.md](workflow.md#merging-is-the-operators)).

## When to comment

Comment **on the issue in work**, on each of these events — don't save them up:

1. **Before starting** — what you are about to do.
2. **An operator decides** — an instruction, approval, refusal or explanation, with its reason. This comment is the record other laws ask for (a merge permission, a release yes).
3. **A piece of work lands** — a commit, a pull request opened or merged, a test run finished (with its numbers).
4. **A finding or a block** — a bug, a failing test, or stopping to wait for the operator. A finding outside the issue becomes a new issue.
5. **Before stopping** — end of session, or before the context is cleared or compacted: what is done, what is next.

Write briefly ([agent.md](agent.md#brief-reports-advisory)). Sign as your division (`**[rune]**`), or your role in a party (`**[rune:coder]**`).

**Keep the gap short (advisory).** Do not go a long stretch of active work without a comment; an hour is a good measure. *Formerly the 1-hour law; an advisory since 2026-12.*

## Starting again

**A division member needs no hand-over.** An agent that starts again — a new session, a cleared or compacted context — reads **the issues assigned to it and their latest comments**, then goes on ([workflow.md](workflow.md#hand-overs-and-fresh-starts)).

## Toward lore

**Each session, a member checks only the open [`amendment`](https://github.com/devneet-id/lore/issues?q=is%3Aissue+is%3Aopen+label%3Aamendment) issues** that name its division (and the `appeal` issues it is in), and answers `<division>: done` ([changing-lore.md](changing-lore.md#when-a-law-changes)). Nothing else in lore is required per session.

---

**Next →** [release.md](release.md) — who decides a release, and when.
