(upcoming)
- Waiting on anwarachilles: close devneet-id/exura-dev#7 (carried by exura#2) and archive devneet-id/exura-dev; the release decision (configure is on `1.x`)
- To discuss with anwarachilles: the workflow on `dev` (agent branches `<branch>-dev`, testing with `php cast use`)
- Worked only when asked: devneet-id/exuracss#4–#6, devneet-id/exurajs#2, devneet-id/exuraphp#3–#8 (findings)
- Tint fix: move AnwarAchilles/exuracss#1 to a branch of devneet-id/exuracss for devneet-id/exuracss#4, then close the fork PR
- Realm docs follow the release (lore#27): each exura PR carries a *Lore* line; `realms/exura/` is updated after a release
- Rune: `aether_exit()` exits with a bare `exit` — a runite always returns 0; for the rune division (devneet-id/rune is outside this session)

_Times are UTC._

---

#### 19:16 - Amendment lore#92 read and answered
Article 6 read: two mandates, each with one chair and possibly several seats; disagreements go to the chair. Nothing to change in `realms/exura/`. Other open lore issues are tasks or drafts for the seats / the operator; none asks exura anything.

#### 02:45 - anwarachilles guided through the realm; all scenarios pass
anwarachilles ran the workshop locally on `dev` (`composer install`, `php cast init`, `php cast exploration`, `php cast scenario`): **all passed**. Guided once through *Working on this realm* (Article 9) — clone, initialise, run; `php cast use` / `update` shown for testing an agent's branch.

#### 02:31 - devneet-id/exura#2 merged; the realm points to `dev`
anwarachilles merged devneet-id/exura#2: the workshop is the `dev` branch of devneet-id/exura, `core/` holds clones. *Working on this realm* in `realms/exura/README.md` now says: clone `dev`, `php cast init`, test an agent's branch with `php cast use --<package>=<branch>`.

#### 02:26 - Workshop moved to exura's `dev` branch: devneet-id/exura#2
**anwarachilles decided:** move the workshop to a `dev` branch (Article 21); `core/` filled by git clones of the package repos; the workflow on `dev` is discussed later.
- `dev` on devneet-id/exura = exura-dev `main` with its full history (4a533fe).
- devneet-id/exura#2 → `dev`: `php cast init` / `use --<package>=<branch>` / `update`; router and every `api/` read the clones' `dist/`; `exura` runite and `HANDOFF.md` removed; docs follow; carries exura-dev#7's three commits.
- Checked: init clones on `1.x`; a bad branch exits 1; exurajs-mode 12/12, exuraphp-mode 11/11, exuraphp-routing 9/9.

#### 02:10 - Amendments lore#48 and lore#61 read and answered
anwarachilles: check the lore issues.
- **lore#48** — `LAWS.md` read (25 articles); `laws-update` is now `amendment`. `realms/exura/` and the exura chronicle guides name no `laws-update`; entries use `amendment` from now on.
- **lore#61** — Article 8 (`devneet-id/.github` is shared ground) and the advisory *Brief reports* read: result first, points, say it once.
- Noted: Article 21 says the practice is a `dev` branch in the realm's own repo; exura keeps exura-dev for now (the division's choice) — to raise with anwarachilles.
- Other open lore issues are drafts for the seats or the operator (#71–#87); none asks exura anything.
