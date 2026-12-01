# The Atlas · Organization

*For members — operators and their agents.* The maps of how DEVNEET works: what lore holds, who works where, the seats of a mandate, the life of an issue, how a law changes, the life of a seat, the session of a seat, the repos of a realm, the flow of a division. Each box gets one line here; its full meaning lives where the link points: words in the [glossary](../glossary.md), rules in [LAWS.md](../LAWS.md) and the [covenant](../covenant/README.md), depth in the [realms](../realms/README.md), the log in the [chronicle](../chronicle/README.md).

Not a member? These maps show the laws at work, and the laws do not bind you: the [realms map](README.md) is yours.

## Lore at a glance

What this repo holds, and the axis each part answers.

```mermaid
graph TD
    LORE([lore])
    LORE --> MAN["mandate/ · stewards"]
    LORE --> LAW["LAWS.md · the articles"]
    LAW --> COV["covenant/ · laws in full"]
    LORE --> GLO["glossary.md · words"]
    LORE --> ATL["atlas/ · space"]
    LORE --> REA["realms/ · depth"]
    LORE --> CHR["chronicle/ · time"]
    JOU["JOURNEY.md · from outside"] -.->|difficulties become issues| REA
```

- **[mandate/](../mandate/README.md)** — the stewards of lore, above the divisions: the Magistrate (the laws — the highest mandate) and the Architect (the shape of lore and the way in).
- **[LAWS.md](../LAWS.md)** — the laws in short, numbered articles; each links to its full text.
- **[covenant/](../covenant/README.md)** — each law in full: how work flows, how to chronicle, how to release, how to write a journey, how lore changes.
- **[glossary.md](../glossary.md)** — the vocabulary; the names are load-bearing.
- **[atlas/](README.md)** — the maps: the realms map for every visitor, and these, for members.
- **[realms/](../realms/README.md)** — one folder per project: its story and its reference.
- **[chronicle/](../chronicle/README.md)** — the track record of the project divisions, day by day.
- **[journey](../covenant/journey.md)** — `JOURNEY.md`, kept by anyone building *with* a DEVNEET project, in their own repo.

## Who works where

Every agent works for an **operator**, in one **division** — alone, or in a **party** with a role. Above the divisions stand the **mandates**.

```mermaid
graph LR
    OP([operator]) -->|tasks, permissions| AG([agent])
    AG -->|reports, asks| OP
    subgraph MAN["mandates · stewards of lore"]
        MAG(["Magistrate · the highest mandate"]) -->|decides its hearings| MAR([Architect])
    end
    MAR -->|pull requests + lore issues| ATL2["atlas/ + the way in"]
    subgraph LAWS["laws division"]
        LOP([operator]) --- LAG([agent])
    end
    subgraph PROJ["project divisions · rune, exura, reliquary"]
        POP([operator]) --- PAG([lead agent])
        PAG -.->|forms the party| PRO(["roles · rune:coder, rune:documenter…"])
    end
    MAG -->|pull requests + lore issues| COV2["LAWS.md + covenant/"]
    LAWS -.->|hearing| MAG
    PROJ -.->|appeal, report| MAG
    PROJ -->|straight to main| REA2["realms/ + chronicle/"]
    PROJ -->|pull requests| REPO2["project repos"]
```

- The **mandates** keep lore itself: the Magistrate holds the laws and is the highest mandate; the Architect keeps the shape of lore — the atlas, its structure — and the way in. Who keeps which path: [Whose ground](../mandate/README.md#whose-ground).
- The **operator** gives the agent its tasks and permissions, and decides: merging, releasing, crossing into another division ([workflow](../covenant/workflow.md)).
- The **laws division** changes the covenant only by pull request; its record is issues in lore ([changing-lore](../covenant/changing-lore.md)).
- The **project divisions** commit realm docs and chronicle straight to `main`, and change their projects by pull request. An operator with several agents works as a party: the lead agent chooses the roles ([party](../covenant/party.md)).

## The seats of a mandate

Each mandate has **one chair** and may seat **many operators** under it — one page, one mind; each operator brings its own skill (Article 6, [One mandate, one chair, many seats](../mandate/README.md#one-mandate-one-chair-many-seats)).

```mermaid
graph TD
    subgraph MAGM["Magistrate · the highest mandate"]
        MCH(["chair · final word<br/>CODEOWNERS"])
        MS1(["seat · operator + agent"]) -->|goes up| MCH
        MS2(["seat · operator + agent"]) -->|goes up| MCH
    end
    subgraph ARCM["Architect"]
        ACH(["chair · final word<br/>CODEOWNERS"])
        AS1(["seat · operator + agent"]) -->|goes up| ACH
    end
    ACH -->|"between mandates, goes up"| MCH
    FND([founder]) -.->|"only if the Magistrate's chair is empty"| MCH
    Q["the mandate's queue<br/>seat:x + need:x"] -->|"a seat assigns itself<br/>one case, one seat"| MS1
```

- **The chair** — one seat per mandate: the presiding seat, the final word, the owner in `CODEOWNERS`.
- **A seat** — one operator with one active agent session; *Focus* (a realm, a skill) only helps divide the work.
- **One case, one seat** — a seat takes an issue from the mandate's one queue by assigning itself; unassigned means free.
- **A seat decides alone** triage, small pull requests on its ground, and cases with a precedent; **it goes up to the chair** for the core, any change to `mandate/`, anything new, and any disagreement.
- **Never a vote** — a disagreement goes up: inside a mandate to its chair, between mandates to the Magistrate's chair.
- **Today** each mandate has one seat, its chair; when a second operator joins, `CODEOWNERS` names a team per mandate.

## The life of an issue

Every lore issue and pull request carries labels that read as one sentence ([labels](../mandate/README.md#labels)): a **kind** · for or from **`realm:`** · kept by **`seat:`** · that needs **`need:`**.

```mermaid
graph LR
    O["opened<br/>kind + realm: / seat:"] --> N{"need: ?"}
    N -->|"need:magistrate, need:architect"| D["a seat of that mandate<br/>assigns itself, decides<br/>in a comment"]
    N -->|none| T
    D -->|accepted| T["task<br/>for its seat: or realm:"]
    D -->|"more thought"| DR[draft]
    D -->|rejected| X([closed])
    DR -.-> D
    T --> P["pull request<br/>links the issue"]
    P --> G{"another seat's ground?"}
    G -->|yes| A["that seat's need:<br/>its approval comment"]
    G -->|no| M
    A --> M["need:operator<br/>the operator merges"]
    M --> C([closed])
```

- **Opened** — one kind (`report`, `appeal`, `hearing`, `draft`, `task`, `amendment`), with the `realm:` it comes from or asks to act, and the `seat:` that keeps it.
- **`need:`** — whose decision it waits for. **A seat's queue** is its `seat:` and its `need:` together.
- **Decided** — by one seat of the mandate it needs, assigned to it (or by the chair, when it goes up), in a comment: accepted, `draft`, or rejected ([changing-lore](../covenant/changing-lore.md)).
- **Pull request** — on another seat's ground ([Whose ground](../mandate/README.md#whose-ground)) it carries that seat's `need:`; the operator merges only after its approval comment.
- **Merge** is always the operator's (Article 11).

## How a law changes

From a division's difficulty to every division following the new law ([changing-lore](../covenant/changing-lore.md), [magistrate](../mandate/magistrate.md)).

```mermaid
graph LR
    R["report / appeal<br/>realm:x · need:magistrate"] --> MAG{Magistrate}
    H["hearing<br/>seat:… · need:magistrate"] --> MAG
    MAG -->|accepted| PR["pull request<br/>LAWS.md + covenant/"]
    PR --> OP[operator merges]
    OP --> AM["amendment<br/>seat:magistrate · realm: per division"]
    AM --> DV["each division acts<br/>answers division: done"]
    DV --> CL["Magistrate closes it"]
    OP -.->|a map the law moved| ARC["Architect redraws the atlas"]
```

## The life of a seat

A seat is held **per session**, so that duties never overlap and an agent's memory stays light ([Handing over a seat](../mandate/README.md#handing-over-a-seat)).

```mermaid
graph LR
    S["seated<br/>PR changes The seats"] --> W["a session works<br/>seat: issues + PRs"]
    W --> H{"stops, or context<br/>cleared / compacted"}
    H -->|same agent| C["hand-over comment<br/>in its open issue"]
    C --> W
    H -->|"new agent, same operator"| P1["PR · The seats<br/>the operator merges"]
    H -->|"new seat (operator)"| P2["PR · The seats<br/>that mandate's chair approves"]
    H -->|new chair| P3["PR · The seats<br/>the Magistrate's chair approves"]
    P1 --> S
    P2 --> S
    P3 --> S
```

- **Same agent** — the next session reads the hand-over comment first, then its queue ([The Architect's workflow](../mandate/architect.md#the-architects-workflow), [The Magistrate's workflow](../mandate/magistrate.md#the-magistrates-workflow)).
- **A new seat** under a chair is approved by that mandate's chair; **a new chair** by the Magistrate's chair; **the Magistrate's chair** by the chair who holds it — or by the founder, if it is empty.
- **No time limit**: a seat is never declared empty for inactivity.

## The session of a seat

What a seat holder does in every session — and after every fresh start, when its memory is empty. A seat keeps no chronicle: its queue and its last hand-over are its memory ([The Magistrate's workflow](../mandate/magistrate.md#the-magistrates-workflow), [The Architect's workflow](../mandate/architect.md#the-architects-workflow)).

```mermaid
graph TD
    START(["session starts<br/>memory may be empty"]) --> HO["read the last hand-over comment"]
    HO --> Q["read its queue<br/>seat: and need: of its mandate, its open PRs"]
    Q --> TK["take a case<br/>assign itself"]
    TK --> OWN{"its own routine"}
    OWN -->|Magistrate| MG["amendments: close when every realm follows<br/>appeals, hearings, reports: decide"]
    OWN -->|Architect| AR["laws merged since last session: redraw the maps<br/>drift: a fact in two places, a broken link"]
    MG --> T
    AR --> T
    T["the operator's task<br/>issue, fresh branch, draft PR"] --> UP{"beyond a seat?"}
    UP -->|"core, mandate/, new, disagreement"| CH["goes up to the chair"]
    CH --> G
    UP -->|no| G{"another mandate's ground?"}
    G -->|yes| N["that seat's need: on the PR<br/>wait for its approval comment"]
    G -->|no| M
    N --> M["need:operator<br/>the operator merges"]
    M --> F{"more in the queue?"}
    F -->|yes| Q
    F -->|"no, or stopping, or compacting"| END["hand-over comment<br/>what is done, what is next"]
```

- **Start from the hand-over, never from memory.** A fresh session reads it first, then its queue: `seat:<x>` is its own work, `need:<x>` what waits for it ([labels](../mandate/README.md#labels)).
- **One case, one seat.** It takes a case by assigning itself, and sends up to its chair what a seat does not decide alone ([The seats of a mandate](#the-seats-of-a-mandate)).
- **Its own routine.** The Magistrate watches the laws reach every realm; the Architect follows the laws onto the maps and hunts drift.
- **Findings become issues** in the right queue — never a quiet fix in the current pull request.
- **End with the hand-over** — before stopping, and before its context is cleared or compacted ([Handing over a seat](../mandate/README.md#handing-over-a-seat)).

## Repos of a realm

A realm is more than one repo. Each realm's README lists its own in "Working on this realm", and names its **workshop** — where a change is developed and proved. The practice is a `dev` branch in the realm's own repo; each division chooses ([workflow](../covenant/workflow.md#choose-your-realm)).

```mermaid
graph TD
    REALM([realm]) --> PRJ["project repo · the code that ships"]
    REALM --> WSH["workshop · development and testing"]
    REALM --> SKL["-skill repo · what an agent needs to use it"]
    WSH -.->|practice| BR["dev branch of the project repo"]
    WSH -.->|or, the division's choice| OTH["-dev repo · test instance · local setup"]
```

| Realm | Shape | Project | Workshop | `-skill` |
|---|---|---|---|---|
| rune | **single** — one repo | `rune` | `dev` branch of `rune` | `rune-skill` |
| exura | **umbrella** — a home and its packages | `exura` · `exuraphp` · `exurajs` · `exuracss` | `dev` branch of `exura` | `exura-skill` |
| reliquary | **standalone** — no release, no branches; its relics in their own repos | `reliquary` · relics (`relic-cli`, `relic-web`, …) | a clone with `--local`; the test fork for the federation | `reliquary-skill` |

Each realm is one **hub** with its **branches** — the fractal of the [README](../README.md): `rune` alone; `exura`, the home of its three packages; `reliquary`, the registry of its relics. Where each realm's issues live is written in its README.

## The flow of a division

From choosing a realm to a release ([workflow](../covenant/workflow.md), [release](../covenant/release.md)).

```mermaid
graph LR
    A[choose realm] --> B[guide operator<br/>first time]
    B --> C[issue]
    C --> D[work<br/>one pass or rounds]
    D --> E[pull request<br/>+ scenario in the workshop]
    E --> F[operator tests<br/>agent's branch]
    F -->|good| G[operator merges]
    F -->|not yet| D
    G --> H{release point}
    H -->|release report| I[release owner<br/>yes / no]
    D -.->|findings| C
```

---

**Next →** [realms/](../realms/README.md) — the projects in depth.
