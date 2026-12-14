# Modes

> A mode is a step away from the origin. Each one is a line in your runite and a folder next to it.

A runite unlocks a mode with Sentinel. Sentinel writes one line under the `require … autoload.php` line, and the mode opens its folder next to the runite with a `README.md` greeting. An unlocked mode is not unlocked twice — Sentinel only tells you. To close a mode, delete its line by hand.

```php
require_once __DIR__ . '/vendor/autoload.php';

Rune\Ethereal::evolution();
Rune\Ethereal::federation();
Rune\Ethereal::liberation();
```

| Mode | Unlock | Line | Folder | Constant | Caption |
|---|---|---|---|---|---|
| — | — | — | — | — | *The Awakening of Void* |
| Evolution | `sentinel --evolution` | `Rune\Ethereal::evolution();` | `@evolution/` | `EVOLUTION` | *The Evolution of Eidos* |
| Federation | `sentinel --federation` | `Rune\Ethereal::federation();` | `@federation/` | `FEDERATION` | *The Federation of Fides* |
| Liberation | `sentinel --liberation` | `Rune\Ethereal::liberation();` | `@liberation/` | `LIBERATION` | *The Liberation of Forte* |

Modes can be open together. The caption of the highest wins: **Liberation > Federation > Evolution > none**.

## The shape of a mode folder
- The main content lives **directly in the root** of the mode folder: runes (PascalCase), `<vendor>/` of relics, `php@<version>/`.
- Extra features become **keys in `<mode>.json`**, not new folders.
- A mode folder belongs to your project and goes into git. `sentinel --gitignore` hides only `vendor/` and every `.echoes/`.

## Evolution — runes of your own
*Eidos* is the form behind a thing: here you rebuild Rune in your own form.

```
@evolution/
├── Ledger/            Ether.php Essence.php Entity.php Manifest.php Phantasm.php
└── README.md
```
- A second autoloader maps `Rune\X\…` → `@evolution/X/…`, registered **after** Composer's: an evolution rune never replaces an origin rune.
- `aether_list_evolution()` lists every PascalCase folder; `aether_list_runes()` adds them after the ten origin runes, and their Phantasm versions join the footer `Version=`.
- Sentinel opens the **EVOLUTION** spells: `--runic-create`, `--runic-delete`, `--phantasm-upgrade`, `--phantasm-repair` ([Sentinel](runites/sentinel.md)).
- Learn it in [Act 3 · Evolution of Eidos](acts/3-evolution-of-eidos/evolution.md).

## Federation — your own reliquary
*Fides* is trust; *foedus* (the pact behind "federation") shares its root. Every reliquary stands on its own, yet they are connected — forks of forks — and the seals (sha256) keep the trust between them.

```
@federation/
├── devneet-id/how-to-casting@0.1.0.rune
├── federation.json
└── README.md
```
```json
{ "updated": "…",
  "reliquary": { "main": "<you>/reliquary", "list": { "<vendor>/<repo>": { "repo": "…", "runite": "cast", "note": "…", "tags": { … } } } } }
```
- `main` is set by `reliquary --initiate --repo=<you>/reliquary`; without it the reliquary is `devneet-id/reliquary`.
- `list` holds plain relics, filled by `--discover` (replaced) and by `--relic`, `--relics`, `--relic-runite` (added).
- The Reliquary opens its **FEDERATION** spells: `--initiate`, `--discover`, `--retrieve` ([Reliquary](runites/reliquary.md)).
- Without federation every relic comes from `devneet-id/reliquary` and nothing is recorded.
- Learn it in [The Reliquary](acts/4-the-beyond/reliquary.md).

## Liberation — portable runtimes
*Forte* is freedom in ability: your app is no longer bound to what the machine it lands on has installed. Liberation keeps **portable runtimes** — any runtime that runs from its own folder, the way PHP does (PHP, Node, Python…). PHP is the first Rune finds by version (`--runtime-install`); any other comes from a link (`--runtime-url`). Running several runtimes is still ahead, with Minister (devneet-id/rune#41).

```
@liberation/
├── php@8.3.36/        php / php.exe, ext/, php.ini
├── node@22/           any runtime taken with --runtime-url
├── oath.json          what this root asks for — travels
├── bond.json          what this machine holds — stays
├── php.d/             your own php.ini settings (*.ini) — travels
├── .gitignore         written by Rune: only oath.json, README.md and php.d/ travel
└── README.md
```
```json
// oath.json
{ "php": "8.3", "node": { "version": "22", "url": { "linux": "https://…", "windows": "https://…" } } }
// bond.json
{ "updated": "…",
  "php": { "version": "8.3.36", "os": "windows", "arch": "x86_64", "source": "…", "sha256": "…", "binary": "php@8.3.36/php.exe", "extensions": ["mbstring", "openssl"] } }
```
- Sentinel opens the **LIBERATION** spells ([Sentinel](runites/sentinel.md)):
  - `--runtime-install[=php@<version>]` (`--os=windows|linux|macos`, `--arch=x86_64|aarch64`); empty takes the version you run now, `--from=local` copies the PHP you run now;
  - `--runtime-url=<archive url> --name=<runtime>@<version> [--sha256=]` — any runtime Rune does not know, from a zip, tar.gz, tar.bz2, tar or a single file;
  - `--runtime-oath` — a fresh clone: every runtime `oath.json` asks for, a kept one or one fetched now;
  - `--runtime-list` (what Rune knows, what you keep), `--runtime-use=<runtime>@<version>`, `--runtime-remove=<runtime>@<version>`, `--runtime-launcher`.
- Rune knows one runtime today: **php**. Downloads show a progress bar.
- **Windows** builds come from windows.php.net (NTS x64, sha256 checked); the base `php.ini` holds `extension_dir = "ext"` and the extensions Rune reaches for (curl, fileinfo, mbstring, openssl, phar, zip — when present).
- **Linux and macOS** builds are static PHP cli builds from static-php (`dl.static-php.dev`); give the full version (`php@8.3.14`) unless it is the PHP you are running.
- **The oath and the bond** (devneet-id/rune#69):
  - `oath.json` is what the root asks for: a version for each runtime, which may be short (`"php": "8.3"` is kept by any 8.3.x), and its links for each OS when Rune does not know the runtime. It travels with the repository.
  - `bond.json` is what this machine holds: the exact version, OS, architecture, source, sha256 and binary. It stays on the machine. Its paths are relative to `@liberation/`, so it names no path, host or user of the machine.
  - `--runtime-remove` touches only this machine: the oath stays, and the newest kept version that keeps it takes the place.
  - An older `liberation.json` becomes `oath.json` and `bond.json` the first time Sentinel reads it.
- **php.ini, in two layers:** every PHP gets a base `php.ini` from Rune, on every OS, and Rune may write it again. Your own settings go in `@liberation/php.d/*.ini`: the launcher adds that folder to `PHP_INI_SCAN_DIR`, so they win over the base and survive a change of version.
- Installer, php.ini tuner and bundler are apps apart from Rune, reading the same oath and bond (devneet-id/rune#69).
- Run your runite with it: `--runtime-launcher` writes `cast.bat` (Windows) or `cast.sh`; or call `@liberation/php@<version>/php cast` yourself.
- A relic made in liberation mode records `::runtime=php@<version>`; opening it where that runtime is missing tells you how to take it.
- Learn it in [Liberation](acts/4-the-beyond/liberation.md).
