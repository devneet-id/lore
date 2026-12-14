# Minister

> Call a runite from plain PHP, or from another runite.

A runite answers on its command line. **Minister** lets code outside it ask the same thing: a PHP script, a web page, a worker of your own, or another runite. It binds to the runite's memory, `.echoes/<runite>/`, calls its casts, and reads its souls. It is the **protocoler**: one way, it never writes into the target's `.echoes`.

Minister needs no flow: plain PHP only loads the autoload and `\Rune\Minister\Manifest`.

## Before the first call
Minister only calls the casts a runite lists in its `rune.json`. Write it once, and again when you add a cast:
```bash
php cast rune --resonance
```

## From plain PHP
A runite named `cast`, with a cast `hello --name`, and a file `native.php` next to it:
```php
<?php
require __DIR__ . '/vendor/autoload.php';
use Rune\Minister\Manifest as Minister;
Minister::ether()::essence()::entity();

Minister::echoes(__DIR__ . '/.echoes/cast');            // bind: the runite file, or false
$answer = Minister::cast('hello --name="two words"');    // quoted parts stay whole
echo $answer['code'] === 0 ? $answer['output'] : $answer['error'];
```
```
$ php native.php
hello two words
```
- `Minister::cast($chain, $timeout = 60)` gives `code`, `output`, `error`, `time` and `timeout`.
- The output comes back plain: no colour (the runite runs with `NO_COLOR`), no screen clears, no footer.
- A cast that runs too long is stopped (TERM, then KILL after 2 seconds) on Linux and Windows alike; `timeout` is then true.
- A cast not in `rune.json` is refused.

## Souls and items
What the runite keeps can be read while it runs:
```php
Minister::soul('greeted');    // one soul (Specter::soul), or null
Minister::soul();             // all of them
Minister::item('cast');       // an item of its .echoes, read under a shared lock
Minister::casts();            // the casts it offers
```

## From another runite
The same calls work inside a cast:
```php
Chanter::cast('ask-the-other', function() {
  Minister::echoes(AETHER_REPO . '/.echoes/ember');
  Whisper::echo(Minister::cast('sum --a=1 --b=2')['output'] . '{{nl}}');
});
```

Try it whole in the scenario `call-a-runite-from-php` on the `dev` branch.

→ Reference: [runes/minister.md](../../runes/minister.md)
