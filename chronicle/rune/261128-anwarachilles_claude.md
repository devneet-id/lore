(upcoming)
- Round 2: ForgeMinister in `dev` (`exploration/@evolution|@federation|@liberation` no longer git-ignored, f5895b1) + an issue in rune with the Minister notes — waiting for his go.
- custom-1 (his scenario): studied; notes given — what to make of it is his call.
- For anwarachilles: archive rune-dev, close rune-dev#13; ruleset on `dev`. lore#45 (report) open.
- Next release: PHP **>=8.2** (*Breaking*). Still open: 1.21.142 published? → realm docs + rune#32 · #41 · #31 · Windows re-run.

_Times are UTC._

---

#### 20:58 - Studied: scenario custom-1 (anwarachilles)
He pulled `dev` work: f5895b1 (the mode folders of `exploration/` no longer ignored, relics still) and c71bec8 `scenario/custom-1` — "I made Specter to be able to do this". What it does: `process --multi=N` casts the runite itself N times through Specter (`{{self}}` = PHP_BINARY + the runite), each copy without `--multi` falls into plain PHP `core.php` (a worker printing 10 lines). The runite is the conductor above PHP, Specter the hands — the same shape as the Minister scheme (Minister → Specter → a runite/PHP → its output). Notes given: no `test` cast, so `php cast scenario` will wait for it and report no proof; `require_once 'core.php'` follows the working folder (`__DIR__` would not); the header comment is copied from engrave-with-sentinel; Specter's default cast opens visible windows (none on a headless bench); Keeper awakened but no begin/end (souls of Specter go through Keeper).
