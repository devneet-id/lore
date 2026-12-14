# Minister

> The protocoler: plain PHP (or another runite) binds to the .echoes of a target runite, calls its casts and reads its souls — one way, never writing there.

Minister lets code outside a runite talk to it. Plain PHP, with no Aether and no flow, binds to the `.echoes/<runite>/` of a target runite, calls its casts as a machine would, and reads its souls and items. A runite can do the same with another runite. It is one way: Minister never writes into the target's `.echoes`.

| | |
|---|---|
| **Version** | `1.1` |
| **Mark** | `VOID` |
| **By** | Anwar Achilles |
| **Introduced in** | Act 3 · Evolution of Eidos (the protocoler since 1.22.140) |
| **Uses** | — (works without a flow: only `\Rune\Minister\Manifest` from the autoload) |
| **Awaken** | `use Rune\Minister\Manifest as Minister;` · `Minister::ether()::essence()::entity();` |

## When to use
- **Plain PHP → runite:** a script, a web page or a worker of your own calls a runite and reads its answer.
- **Runite → runite:** one runite calls another without a shell of its own.
- Reading the souls a runite keeps (`Specter::soul`), or one of its items, while it runs.

## In code
```php
// plain PHP, next to a runite named cast (php cast rune --resonance has written its rune.json)
require __DIR__ . '/vendor/autoload.php';
use Rune\Minister\Manifest as Minister;
Minister::ether()::essence()::entity();

Minister::echoes(__DIR__ . '/.echoes/cast');           // the runite file, or false
$answer = Minister::cast('hello --name="two words"');   // ['code', 'output', 'error', 'time', 'timeout']
if ($answer['code'] === 0) {
  echo $answer['output'];                               // no colour, no footer
}
$greeted = Minister::soul('greeted');                    // a soul of the target, or null
```

## Manifest
Call from your code: `Minister::name(...)`.

| Method | Note |
|---|---|
| `echoes( String $path )` | Binds to a target runite by its .echoes folder (.echoes/&lt;runite&gt;/): the runite file, or false |
| `cast( String $chain, Int $timeout = MINISTER_TIMEOUT )` | Calls a cast of the target runite and gives its answer: [code, output, error, time, timeout] |
| `soul( String $name = "" )` | Reads the souls of the target runite: all, or one by name |
| `item( String $name )` | Reads an item of the target .echoes (cast, soul, rune, …) under a shared lock; null when missing |
| `casts()` | The casts the target runite offers (from its rune.json) |

## Entity
The logic. Other runes call these functions too.

| Function | Note |
|---|---|
| `minister()` | Main entity |
| `minister_echoes( String $path )` | Binds Minister to a target runite by its .echoes folder: the runite file, or false when there is none |
| `minister_runite()` | The runite of the bound .echoes: .echoes/&lt;runite&gt;/ sits next to &lt;runite&gt;; false when it is not there |
| `minister_read( String $name )` | Reads an item of the bound .echoes (&lt;name&gt;.json) under a shared lock, so a runite writing it at the same time is waited for; null when missing |
| `minister_soul( String $name = "" )` | The souls of the target runite: all of them, or one by name (null when missing) |
| `minister_casts()` | The casts the target runite offers, from its rune.json (php &lt;runite&gt; rune --resonance writes it): a list, empty when unknown |
| `minister_cast( String $chain, Int $timeout = MINISTER_TIMEOUT )` | Calls a cast of the target runite (the message goes in as the cast chain, the answer is its output): [code, output, error, time, timeout] |
| `minister_chain( String $chain )` | Splits a cast chain into arguments, keeping quoted parts whole (--name="two words") |
| `minister_clean( String $output )` | Takes the human parts off an output: colour codes, screen clears and the footer line (◇Version=…) |

## Ether
Constants — truth that never changes.

| Constant | Note |
|---|---|
| `MINISTER` | Flag to indicate Minister is engraved. |
| `MINISTER_TIMEOUT` | How long a cast may run before Minister stops it (seconds; 60). |

## Essence
Globals — state that changes as the flow goes on.

| Global | Note |
|---|---|
| `MINISTER` | Flag to indicate Minister is active. |
| `MINISTER_ECHOES` | The .echoes folder of the target runite (.echoes/&lt;runite&gt;/), set by Minister::echoes(). |

## Notes
- Minister only calls the casts listed in the target's `rune.json`: run `php <runite> rune --resonance` once to write it. Any other cast is refused.
- The target runs with `NO_COLOR`, and the answer comes back without the footer, ready for a machine to read.
- On a timeout Minister stops the cast (TERM, then KILL after 2 seconds), on Linux and Windows alike, and `timeout` is true.
- Breaking in 1.22.140: the familiar (AI) API `Minister::ask()` / `Minister::say()` is gone.
- Seen in the scenario `call-a-runite-from-php` (plain PHP and runite → runite).

---
*Generated from `Minister/Phantasm.php` (version 1.1). Read it live with `php cast grimoire --runic=Minister`.*
