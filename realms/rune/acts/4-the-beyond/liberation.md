# Liberation

> The Liberation of Forte — your app is no longer bound to what the machine it lands on has installed.

*Forte* is freedom in ability. Liberation keeps **portable runtimes** next to the runite — any runtime that runs from its own folder, the way PHP does: PHP, Node, Python… — so the app runs the same wherever it goes. PHP is the first one Rune finds by version; others come from a link. Running a cast on several runtimes (launchers `cast.bat` / `cast.sh` in `@liberation/`, anchored to the root `.echoes/`) is still ahead, carried by Minister (devneet-id/rune#41).

→ Reference: [Modes](../../modes.md#liberation--portable-runtimes) · [Sentinel](../../runites/sentinel.md)

## Unlock it
```bash
php cast sentinel --liberation
```
```
::S E N T I N E L
[√] The Liberation of Forte is unlocked: Rune\Ethereal::liberation();
[i] Read @liberation/README.md
```
The entrance now reads *The Liberation of Forte* — the highest caption of all modes.

## Take a runtime
```bash
php cast sentinel --runtime-install
```
```
SENTINEL :: Runtime Install
[i] php@8.3.6 for linux x86_64: https://dl.static-php.dev/static-php-cli/common/php-8.3.6-cli-linux-x86_64.tar.gz
 ////////////////////////////// 100% 12.40MB / 12.40MB
[√] Runtime kept: @liberation/php@8.3.6/
[i] Run with it: @liberation/php@8.3.6/php cast · or write a launcher: --runtime-launcher
```
- Without a value it downloads the version you are running now; `--from=local` copies the PHP you run instead. Ask for another: `--runtime-install=php@8.3`.
- Take one for another system: `--os=windows|linux|macos`, `--arch=x86_64|aarch64` — a Linux machine can prepare the runtime of a Windows app.
- **Windows** builds come from windows.php.net (`php@8.3` is enough: the newest 8.3, checked by its sha256). Its base `php.ini` holds `extension_dir = "ext"` and the extensions Rune reaches for.
- **Linux and macOS** builds are static PHP from static-php; give the full version (`php@8.3.14`) unless it is the PHP you are running.

```
@liberation/
├── php@8.3.36/        php.exe, ext/, php.ini (the base, from Rune)
├── oath.json          what this root asks for ("php": "8.3") — commit it
├── bond.json          what this machine holds — stays here
├── php.d/             your own php.ini settings — commit them if you like
├── .gitignore         written by Rune: only oath.json, README.md and php.d/ travel
└── README.md
```

## Another machine, a fresh clone
The oath travels with your repository, but the runtimes and the bond do not. On another machine:
```bash
php cast sentinel --runtime-oath             # takes every runtime oath.json asks for
```
A short version (`"php": "8.3"`) is kept by any 8.3.x: windows.php.net and static-php do not always have the same patch.

## Another runtime, from a link
Rune knows **php** (see `--runtime-list`). Anything else comes from a link to its archive — zip, tar.gz, tar.bz2, tar — or a single file:
```bash
php cast sentinel --runtime-url=https://nodejs.org/dist/v22.11.0/node-v22.11.0-linux-x64.tar.gz --name=node@22.11.0
```
It lands in `@liberation/node@22.11.0/` (a single top folder is flattened). Add `--sha256=<hash>` to check the download.

## Run with it
```bash
php cast sentinel --runtime-launcher         # writes cast.bat (Windows) or cast.sh
./cast.sh build                              # the runite, on the PHP in use
```
The launcher gives PHP its base `php.ini` and adds `@liberation/php.d/`. A file like `@liberation/php.d/app.ini` with `memory_limit = 512M` wins over the base, and stays when you change PHP version.
Or call it yourself:
```bash
@liberation/php@8.3.36/php.exe cast          # Windows
@liberation/php@8.3.6/php cast               # Linux, macOS
```

## Keep it tidy
```bash
php cast sentinel --runtime-list             # what Rune knows, what you keep, the one in use
php cast sentinel --runtime-use=php@8.3.6    # make a kept runtime the one in use
php cast sentinel --runtime-remove=php@8.3.36
```

## Notes
- PHP needs `curl` or `allow_url_fopen` (and openssl for `https`) to download, and the `phar` extension to open the archive.
- A runtime is large (tens of MB) and stays on its machine: `oath.json` tells another machine which PHP the app expects, and `--runtime-oath` takes it there.
- `bond.json` names no path, host or user of your machine; it still stays home, as the `.gitignore` of Rune says.
- An older `liberation.json` becomes `oath.json` and `bond.json` the first time Sentinel reads it.
- A relic made in liberation mode records `::runtime=php@<version>`; whoever opens it is told which PHP to take.
- Liberation can be open together with [Evolution](../3-evolution-of-eidos/evolution.md) and [Federation](reliquary.md).
