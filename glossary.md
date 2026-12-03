# Glossary
 
The shared, lore-driven vocabulary of DEVNEET. These names are load-bearing — they map to real constructs across the realms. Read this before any code. Grouped by realm; everything ultimately centers on Rune. Rune's complete glossary lives in [realms/rune/glossary.md](realms/rune/glossary.md).
 
## Shared
 
- **DEVNEET** — the open developer community (Indonesia) behind these projects.
- **realm** — one project in the ecosystem (rune, reliquary, exura). Nodes on the atlas.
- **lore** — the body of knowledge/story of a thing (also the name of this repo). A realm has no `lore/` folder of its own ([covenant/workflow.md](covenant/workflow.md#the-shape-of-a-realm)).
- **engineer** — a member of a project division: an operator, or an agent working for one. Its memory is its realm's hub issues ([covenant/chronicle.md](covenant/chronicle.md)).
- **journey** — `JOURNEY.md`: the road of someone building *with* a DEVNEET project, start to end, kept in their own repo and shared so DEVNEET can fix what was hard ([covenant/journey.md](covenant/journey.md)). The other side of a division's issue memory.
- **codex** — _(coming soon)_ a separate store of small reusable code (e.g. cast-build snippets).
- **workshop** — where a project is developed and tested: scenarios, trials, the proof that a change works; an operator tests an agent's branch there before merging. The practice is a **`dev` branch** in the realm's own repo (rune); a `-dev` repo (`exura-dev`) or a test instance (reliquary) is the division's choice. See [covenant/workflow.md](covenant/workflow.md#choose-your-realm).
- **-dev repo** — a workshop kept as a separate repo (`exura-dev`). Still allowed; the practice now is a `dev` branch instead.
- **appeal** — the label of a lore issue in which a division gives input on, or appeals against, a law; discussed in its comments, closed with the Magistrate's decision. See [covenant/changing-lore.md](covenant/changing-lore.md#input-and-appeals).
- **report** — the label of a lore issue in which a division reports a change inside its own realm, for the record; it asks no decision (an `appeal` does). See [covenant/changing-lore.md](covenant/changing-lore.md#reports).
- **LAWS.md** — the laws of DEVNEET in short, numbered articles; each links to its full text in `covenant/`. Numbers are fixed. See [LAWS.md](LAWS.md).
- **amendment** — the label of a lore issue (`AMENDMENT: Article <n> — …`) that tells the project divisions a law changed — it replaced `laws-update` — and what each must do; each answers with a comment `<division>: done`. See [covenant/changing-lore.md](covenant/changing-lore.md#when-a-law-changes).
- **mandate** — an authority above the divisions, held by the stewards of lore: one chair and any number of seats. Two exist — Magistrate and Architect. Not a division, not a role. See [mandate/](mandate/README.md).
- **seat** — one operator with one active agent session, sitting in a mandate. See [mandate/](mandate/README.md#one-mandate-one-chair-many-seats).
- **chair** — the one seat of a mandate that presides: its final word, the owner in `CODEOWNERS`. A disagreement goes up to it, never to a vote. See [mandate/](mandate/README.md#one-mandate-one-chair-many-seats).
- **Magistrate** — the mandate that decides the laws, and the highest mandate; its chair has the final word. See [mandate/magistrate.md](mandate/magistrate.md).
- **Architect** — the mandate that keeps the shape of lore — the atlas, the structure, the way in — below the Magistrate. See [mandate/architect.md](mandate/architect.md).
- **party** — one operator's agents in one division, formed by the lead agent (or by the operator, as head, without one); each agent has a role. See [covenant/party.md](covenant/party.md).
- **role** — an agent's share of a party's work, named `<division>:<role>` (`rune:coder`, `rune:documenter`, `rune:publisher`); divides the work, never the powers. See [covenant/party.md](covenant/party.md).
- **lead agent** — the first agent an operator works with in a division; it forms the party and chooses the roles. See [covenant/party.md](covenant/party.md).
- **labels** — lore's labels read as one sentence: a kind (`report`, `draft`, …) · `realm:` (from or for which realm) · `seat:` (kept by which seat) · `need:` (waits for whom). The one list is in [mandate/README.md](mandate/README.md#labels).
- **hearing** — the label of a lore issue in which a laws-division member proposes a change to the covenant, for the Magistrate to decide. See [mandate/magistrate.md](mandate/magistrate.md#the-laws-division).
- **operator** — a person in DEVNEET: every member who is not an agent is an operator, and every agent works for one. The operator gives the agent its tasks and its permissions (merging, releasing, crossing into another division), and answers for what it decides. Lore speaks of **operators and agents**, never of "humans". See [covenant/workflow.md](covenant/workflow.md).
- **round** — one part of a single problem that an operator split into several passes, named `part 1/3 of #12`. Never a set of issues, never numbered across the project, never a release trigger. See [covenant/workflow.md](covenant/workflow.md).
## Rune
 
- **Rune** — a modular unit of the framework; "something not yet known" until invoked.
- **Ethereal** — the bootstrap surface (`Rune\Ethereal`): awakening and the three modes.
- **Ether** — truth that does not change but always has meaning (constants / config).
- **Essence** — what changes over time (state / flow).
- **Entity** — what makes other things change (behaviour / logic). Entities call other entities — this is how runes interconnect.
- **Manifest** — connects things so they work together; forwards calls to entities.
- **Phantasm** — the living contract that replaces Reflection (version, user, note, mark, link, node).
- **Awakening** — starting from anywhere (`Ethereal::awakening()`).
- **Evolution** — creating your own runes beside the origin ones (`@evolution/`); caption *The Evolution of Eidos*.
- **Federation** — keeping your own reliquary and its relics (`@federation/`); caption *The Federation of Fides*.
- **Liberation** — keeping **portable runtimes** next to the runite (`@liberation/<runtime>@<version>/`: PHP, Node, Python…; PHP the first); caption *The Liberation of Forte*. Running several runtimes will be carried by Minister (still being designed).
- **Echoes** — persisted memory in `.echoes/` (kept by Keeper).
- **Arcane** — the phased process log recorded by Aether.
- **Runite (built-in)** — the runites Rune carries in `@runite/`: awakening, rune (the main hall), grimoire, reliquary, sentinel. Once called *Bindrune*.
- **Grimoire** — live system inspection (`php cast grimoire`).
- **Sentinel** — the guard of a runite: unlocks the modes, inserts/removes runes, shapes your own runes, keeps portable runtimes.
- **cast** — the app file, and a registered command.
- **runite** — a `cast` app (any project built on Rune).
- **spell** — a command option (`--name` or `--name=value`).
- **echo** — a note on a cast; also Whisper's styled output.
- **zero trust** — a guarded execution mode for breaking changes.
## Reliquary
 
- **Artefact** — the old name of a relic (older `.rune` files carry an `ARTEFACT` block).
- **Relic** — a `.rune` file: a sealed snapshot of a runite (code + echoes + shards). Like a Docker image.
- **Shard** — a file carried by a relic, listed with `Keeper::shard()` (nothing becomes a shard on its own).
- **Reliquary** — a federated registry recording where relics rest and their seals.
- **Seal** — the sha256 of a `.rune` at the time it was listed.
- **Nexus** — the map of a reliquary's forks (`nexus.json`).
- **Fides / Foedus** — trust / pact; the root of the federation idea.
## Exura
 
- **Exura** — the minimalist, semantic-first framework series; independent of Rune.
- **exuraphp** — the backend micro-framework (PHP).
- **exurajs** — the frontend micro-framework (JavaScript).
- **exuracss** — the semantic-first CSS framework.
- **semantic-first** — style and structure follow meaning (semantic HTML), not utility classes.
## Quick analogies
 
- Rune ≈ a lazy, modular PHP foundation (runes instead of services, no bootstrap).
- Relic ≈ Docker image; Reliquary ≈ a federated Docker Hub with no central server.
- Phantasm ≈ Reflection, but declared and alive.
- Grimoire ≈ a live, self-describing inspector.

---

**Next →** [atlas/](atlas/README.md) — the maps.
