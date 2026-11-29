# Projects

Depth, one folder per project (realm). Each realm is **flat**: its pages sit at the realm's root, under one README that says how they are laid out — which folders tell the story, which are technical. There are no `lore/` or `reference/` wrappers; the layout inside is the division's choice ([the shape of a realm](../covenant/workflow.md#the-shape-of-a-realm)).

Cross-project material lives up a level: the map in [atlas/](../atlas/), the vocabulary in [glossary.md](../glossary.md). The track record of the work lives in [chronicle/](../chronicle/); tasks live in each repo's issues.

## Index

- **[rune/](rune/)**: the lore-driven, modular foundation beneath PHP.
- **[reliquary/](reliquary/)**: the Federated Relic Registry for Rune.
- **[exura/](exura/)**: the minimalist framework series (exuraphp, exurajs, exuracss).

## Who reads a realm

- **Using a DEVNEET project?** The realm you use is all you need, with [covenant/journey.md](../covenant/journey.md). Its pages describe what you actually get: the released version.
- **A member working on it?** Start from its README's *Working on this realm*; go into the folders it points to only when the work needs it ([covenant/agent.md](../covenant/agent.md#carry-little)).

## For members

How a realm is kept and shaped is law, and lives in one place — read it there:

- **Who keeps it, and how its docs follow the release:** [covenant/workflow.md](../covenant/workflow.md#choose-your-realm) ([docs follow the release](../covenant/workflow.md#docs-follow-the-release)); its division commits it straight to `main` ([changing-lore.md](../covenant/changing-lore.md)).
- **What its README must have, and its flat shape:** [the shape of a realm](../covenant/workflow.md#the-shape-of-a-realm); what *Working on this realm* lists: [choose your realm](../covenant/workflow.md#choose-your-realm).
- **Who keeps which path** — the realm, its chronicle, its atlas page: [Whose ground](../mandate/README.md#whose-ground).

> **Adding a project?** A new realm changes the structure of lore, so propose it first as an issue labelled `seat:architect`, for the [Architect](../mandate/architect.md). Once agreed, its division creates `realms/<name>/` — flat, with its `README.md` (with *Working on this realm*) — and its `chronicle/<name>/`. The Architect links it here, in the root README and in the atlas.

---

**Next →** members: the README of the realm you work on (above), then [chronicle/README.md](../chronicle/README.md). Users: the realm you use is the end of your path.
