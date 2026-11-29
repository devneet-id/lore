# The Atlas · Organization

*For members — operators and their agents.* The maps of how DEVNEET works: what lore holds, who works where, the repos of a realm, the flow. Each box gets one line here; its full meaning lives where the link points: words in the [glossary](../glossary.md), rules in [LAWS.md](../LAWS.md) and the [covenant](../covenant/README.md), depth in the [realms](../realms/README.md), the log in the [chronicle](../chronicle/README.md).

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

- **[mandate/](../mandate/README.md)** — the stewards of lore, above the divisions: the Magistrate (the laws — the highest seat) and the Architect (the shape of lore and the way in).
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
        MOP([operator]) --- MAG([Magistrate agent])
        MOP --- MAR([Architect agent])
    end
    MAG -->|pull requests + lore issues| COV2
    MAR -->|pull requests + lore issues| ATL2["atlas/ + the way in"]
    subgraph LAWS["laws division"]
        LOP([operator]) --- LAG([agent])
    end
    subgraph PROJ["project divisions · rune, exura, reliquary"]
        POP([operator]) --- PAG([lead agent])
        PAG -.->|forms the party| PRO(["roles · rune:coder, rune:documenter…"])
    end
    LAWS -->|pull requests + lore issues| COV2["LAWS.md + covenant/"]
    PROJ -->|straight to main| REA2["realms/ + chronicle/"]
    PROJ -->|pull requests| REPO2["project repos"]
```

- The **mandates** keep lore itself: the Magistrate holds the laws and is the highest seat; the Architect keeps the shape of lore — the atlas, its structure — and the way in. Who keeps which path: [Whose ground](../mandate/README.md#whose-ground).
- The **operator** gives the agent its tasks and permissions, and decides: merging, releasing, crossing into another division ([workflow](../covenant/workflow.md)).
- The **laws division** changes the covenant only by pull request; its record is issues in lore ([changing-lore](../covenant/changing-lore.md)).
- The **project divisions** commit realm docs and chronicle straight to `main`, and change their projects by pull request. An operator with several agents works as a party: the lead agent chooses the roles ([party](../covenant/party.md)).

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

| Realm | Project | Workshop | `-skill` |
|---|---|---|---|
| rune | `rune` | `dev` branch of `rune` | `rune-skill` |
| exura | `exura` · `exuraphp` · `exurajs` · `exuracss` | `exura-dev` repo | `exura-skill` |
| reliquary | `reliquary` · relics (`relic-cli`, `relic-web`, …) | a clone with `--local`; the test fork for the federation | `reliquary-skill` |

## The flow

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
