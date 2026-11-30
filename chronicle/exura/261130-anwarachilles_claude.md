(upcoming)
- Waiting on anwarachilles: devneet-id/exura#2 (workshop on `dev`, core/ = clones; carries exura-dev#7); then close exura-dev#7 and archive exura-dev; then the release decision (configure is on `1.x`)
- To discuss with anwarachilles: the workflow on `dev` (agent branches `<branch>-dev`, testing with `php cast use`)
- After #2: `realms/exura/README.md` *Working on this realm* points to `dev`
- Worked only when asked: devneet-id/exuracss#4–#6, devneet-id/exurajs#2, devneet-id/exuraphp#3–#8 (findings)
- Tint fix: move AnwarAchilles/exuracss#1 to a branch of devneet-id/exuracss for devneet-id/exuracss#4, then close the fork PR
- To do with anwarachilles: guide him once through *Working on this realm* (clone, `php exura`, test a branch) and record it
- Realm docs follow the release (lore#27): each exura PR carries a *Lore* line; `realms/exura/` is updated after a release
- Rune: `aether_exit()` exits with a bare `exit` — a runite always returns 0; for the rune division (devneet-id/rune is outside this session)

_Times are UTC._

---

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
