The search field at the top of the library finds demos in all your folders at once. This page
describes everything it understands; **Search Syntax**, in the main menu, has a short version of
it in the app.

The search runs as you type, and colors the fields and the operators it reads. When it can't
make sense of something, the field underlines it, and a bar above the list says what's wrong.

## Words

A search finds the demos that have **every word** you type in their file name, map, server,
recording player, tags or bookmarks. Case and accents don't matter, and a word only has to be part
of a name: `upward` finds `pl_upward`.

| Search | Finds |
| --- | --- |
| `upward uncletopia` | Demos with both words |
| `"good game"` | The phrase, as it's written |
| `upward OR borneo` | Demos with either word |
| `-upward` | Demos without the word; `NOT upward` does the same |
| `(upward OR borneo) uncletopia` | Parentheses group words |

- `OR` and `NOT` count only in capitals: `or` and `not` are words like any other.
- Words side by side go together before `OR`: `a b OR c` is `(a b) OR c`.
- `-` leaves out only at the start of a word, so `cp-orange` is one word.
- A `"` starts a phrase only at the start of a word, so `5"9` is just text. Inside a phrase,
  `\"` is a quote and `\\` a backslash: `"5\"9 x"`.
- A SteamID on its own, in any form, finds the demos that player is in (see
  [Players and classes](#players-and-classes)).

## Fields

A field looks into one part of a demo: `map:upward` finds the demos whose map has `upward` in it.

| Field | Looks into |
| --- | --- |
| `name:` | The file name |
| `map:` | The map |
| `server:` | The server's name or address |
| `client:` | The player who recorded the demo, by name or SteamID; `SourceTV Demo` for SourceTV demos |
| `player:` | Any player, by a name they had or by their SteamID, in any form, or their profile's address |
| `class:` | A class a player played, e.g. `class:medic` |
| `tag:` | A tag |
| `event:` | The text of a bookmark or killstreak |
| `folder:` | The folder's label or path |
| `recorded:` | When it was recorded, e.g. `recorded:2026-10` or `recorded:-7d` |
| `length:` | How long it plays, e.g. `length:>20min` or `length:10:00..30:00` |
| `size:` | The file's size, e.g. `size:>100MB` |
| `type:pov`, `type:stv` | Demos a player recorded, or SourceTV |
| `has:tags`, `has:events`, `has:bookmarks`, `has:killstreaks` | Demos with any; `-has:tags`, without |
| `has:played` | Demos you've played from Fragbook, or marked as played; `-has:played`, the others |

The field names don't care about case: `Map:` is `map:`. A name that isn't a field is searched
as text, and the bar asks whether you meant the field it's closest to, as for `palyer:`.

A field takes an **operator** after its name:

| Search | Finds |
| --- | --- |
| `map:upward` | The map has `upward` in it |
| `map:=pl_upward` | The map is `pl_upward`, all of it |
| `map:!=pl_upward` | The map is anything but `pl_upward` |
| `-map:upward` | The map doesn't have `upward` in it |
| `map:(upward OR borneo)` | Either: the field applies to each value in the parentheses |
| `server:"Uncletopia \| Seattle"` | A value with spaces, in quotes |

Dates, lengths and sizes also compare, with `<`, `<=`, `>` and `>=`, and take ranges, `a..b` (see
[Dates, lengths and sizes](#dates-lengths-and-sizes)).

## Players and classes

The players in a demo, and the classes they played, are known once Fragbook has analyzed the demo,
which it does in the background (unless that's turned off in the settings, or paused while TF2
runs). Until then, a search about players can't tell whether the demo matches: the bar below the
list counts those demos as **not analyzed yet**, and they show up once they are. The same goes for
`server:` in POV demos, whose header has only the server's address: its name comes from the
analysis.

A player can be named by any name they had in the demo, or by their **SteamID**, in any of the
forms Steam and the game write it:

| Search | Finds |
| --- | --- |
| `player:76561197970669109` | That player, by their 64-bit SteamID |
| `player:[U:1:10403381]` | The same player, as the game writes the ID |
| `player:STEAM_0:1:5201690` | The same player, in the older form |
| `player:https://steamcommunity.com/profiles/76561197970669109` | The same player, by their profile's address |
| `player:(mad max)` | One player with both words in a name |
| `player:a player:b` | Demos with both players |

A custom profile address (`steamcommunity.com/id/<name>`) can't be searched for, since only Steam
knows whose it is: use the SteamID the profile shows.

A **class describes the player named beside it**, by `player:`, or by `client:` where there's no
`player:`. On its own, it's about anyone in the demo. A class counts once it was played for more
than a second.

| Search | Finds |
| --- | --- |
| `player:76561197970669109 class:scout` | That player played Scout |
| `(player:a class:medic) (player:b class:scout)` | Each with a class of their own |
| `client:yourname class:spy` | You played Spy, in a demo you recorded (with your name or SteamID) |
| `client:yourname player:x class:medic` | x played Medic in a demo you recorded |
| `class:spy` | Anyone played Spy |
| `-class:medic` | Nobody played Medic |

The classes are `scout`, `soldier`, `pyro`, `demoman`, `heavy`, `engineer`, `medic`, `sniper` and
`spy`; `demo`, `heavyweapons`, `engi` and `engie` work too.

## Dates, lengths and sizes

**`recorded:`** goes by your computer's time zone.

| Search | Finds |
| --- | --- |
| `recorded:2026` | Recorded in 2026; a month is `2026-10`, a day `2026-10-31` |
| `recorded:-30d` | In the last 30 days; `-2w` is two weeks, `-6m` six months, `-1y` a year |
| `recorded:<2026-06` | Before June 2026; `<=` takes June in too |
| `recorded:>2026-06` | After June 2026; `>=` takes June in too |
| `recorded:2026-01..2026-03` | From January to the end of March |

**`length:`** is how long the demo plays. A length is written `1h30min`, `20min`, `90s`, `3:30`
or `1:02:03`; `m` alone isn't a unit, as in dates it's months. A length without a comparison
matches only that exact length, to the second, so you'll mostly want one:

| Search | Finds |
| --- | --- |
| `length:>20min` | Longer than 20 minutes |
| `length:<=10:00` | Ten minutes or shorter |
| `length:28min..31min` | Between 28 and 31 minutes |

**`size:`** is the file's size, in `B`, `kB`, `MB`, `GB` or `TB`, as the details page shows it.

| Search | Finds |
| --- | --- |
| `size:56.2MB` | What the details show as 56.2 MB: the size rounded as precisely as it's typed |
| `size:>100MB` | Larger than 100 MB |
| `size:10MB..60MB` | Between 10 and 60 MB |

Either end of a range can be left out: `length:20min..` is 20 minutes or longer, and
`size:..10MB` 10 MB or smaller.

## While you type

The last thing you type is taken as still being typed: a value that isn't whole yet, such as
`recorded:2026-1` on its way to `2026-10`, is left out of the search until it is, rather than
being a mistake. Anything else the search can't read, such as `recorded:2026-13`, finds nothing,
and the bar says why.

The field completes what you type, from your library: the field names, then the values the
library has for them, such as file names, maps, servers, the recording players, tags, bookmarks
and the players' names. Up and Down choose, Tab or Return takes
the one chosen, and Escape closes the list.

## Examples

| Search | Finds |
| --- | --- |
| `upward -tag:watched` | Demos on Upward you haven't tagged as watched |
| `-has:played recorded:-7d` | This week's demos you haven't played yet |
| `type:stv player:76561197970669109 class:medic` | SourceTV demos where that player played Medic |
| `map:(process OR gullywash) length:>25min` | Long games on Process or Gullywash |
| `has:bookmarks folder:scrims` | Demos with bookmarks in your scrims folder |
| `server:uncletopia class:spy -class:medic` | Uncletopia games with a Spy and no Medic |
