The search field at the top of the library finds demos in all your folders at once. This page
describes everything it understands; **Search Syntax**, in the main menu, has a short version of
it in the app.

The search runs as you type, and colors the fields and the operators it reads. When it can't
make sense of something, the field turns red and underlines it, and a bar above the list says
what's wrong, with a button that opens Search Syntax.

## Words

A search finds the demos that have **every word** you type in their file name, map, server,
recording player, tags or bookmarks. Case and accents don't matter, and a word only has to be
part of a name: `upward` finds `pl_upward`.

| Search | Finds |
| --- | --- |
| `upward uncletopia` | Demos with both words |
| `"good game"` | The phrase, its words together and in that order |
| `upward OR borneo` | Demos with either word |
| `-upward` | Demos without the word; `NOT upward` does the same |
| `(upward OR borneo) uncletopia` | Parentheses group words |

- `OR`, `NOT` and `AND` count only in capitals: `or`, `not` and `and` are words like any other.
  `AND` is what a space already means, so `upward AND uncletopia` is `upward uncletopia`.
- Words side by side go together before `OR`: `a b OR c` is `(a b) OR c`.
- `-` leaves out only at the start of a word, so `cp-orange` is one word.
- A `"` starts a phrase only at the start of a word or of a field's value, so `5"9` is just
  text. Inside a phrase, `\"` is a quote and `\\` a backslash: `"5\"9 x"`.
- A SteamID on its own, in any form, finds the demos that player is in (see
  [Players](#players)).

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
| `chat:` | What a player said in the chat, e.g. `chat:gg` (see [Chat](#chat)) |
| `kill:` | A kill a player made, by its weapon, the victim's class, or `drop` or `airshot` (see [Kills](#kills)) |
| `tag:` | A tag |
| `bookmark:` | The text of a bookmark |
| `folder:` | The folder's label or path |
| `recorded:` | When it was recorded, e.g. `recorded:2026-10` or `recorded:-7d` |
| `length:` | How long it plays, e.g. `length:>20min` or `length:10:00..30:00` |
| `size:` | The file's size, e.g. `size:>100MB` |
| `kills:`, `deaths:`, `assists:`, `ubers:`, `headshots:`, `backstabs:`, `dominations:` | A player's kills, deaths and so on, as the scoreboard counts them, e.g. `kills:>=30` (see [Counts](#counts)) |
| `airshots:` | A player's hits on an enemy blast jumping |
| `streak:` | The most kills a player made in one life, e.g. `streak:>=10` |
| `type:pov`, `type:stv` | Demos a player recorded, or SourceTV |
| `has:tags`, `has:bookmarks` | Demos with any; `-has:tags`, without |
| `has:played` | Demos you've played from Fragbook, or marked as played; `-has:played`, the others |

The killstreaks TF2 marks in a demo, which its details list with the bookmarks, aren't searched:
words, `bookmark:` and `has:bookmarks` leave them out. `streak:` finds streaks instead, any
player's, in SourceTV demos too.

The field names don't care about case: `Map:` is `map:`. A name that isn't a field is searched
as text, and the bar asks whether you meant the field it's closest to, as `player:` for
`palyer:`.

A field takes an **operator** after its name:

| Search | Finds |
| --- | --- |
| `map:upward` | The map has `upward` in it |
| `map:=pl_upward` | The map is `pl_upward`, all of it; `==` does the same |
| `map:!=pl_upward` | The map is anything but `pl_upward`; `<>` does the same |
| `-map:upward` | The map doesn't have `upward` in it |
| `map:(upward OR borneo)` | Either: the field applies to each value in the parentheses |
| `server:"Uncletopia \| Seattle"` | A value with spaces, in quotes |

Dates, lengths, sizes and counts also compare, with `<`, `<=`, `>` and `>=`, and take ranges,
`a..b` (see [Dates, lengths and sizes](#dates-lengths-and-sizes)).

## Players

The players in a demo, and what they played, did and said, are known once Fragbook has analyzed
the demo, which it does in the background (unless that's turned off in the settings, or paused
while TF2 runs; see [Background analysis](Files-and-settings#background-analysis)). Until then,
a search about players can't tell whether the demo matches: the bar below the list counts those
demos as **not analyzed yet**, and they show up once they are. It counts the demos that
**couldn't be analyzed** too, which such a search can't tell about either.

`server:` is about the demo, but a POV demo's header has only the server's address. Fragbook
reads the server's name from the start of the demo as it adds it to the library, so only a POV
demo whose start doesn't name the server waits for the analysis.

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
knows whose it is: use the SteamID the profile shows. A name finds whoever had it, and misses the
demos where the player had another, so the search field completes a player to their SteamID (see
[While you type](#while-you-type)).

### What players did

A class, a kill, a count or a line of chat **describes the player named beside it**, by `player:`,
or by `client:` where there's no `player:`. On its own, it's about anyone in the demo, and two of
them can be about two players. Inside `player:( … )`, they're all about one player.

| Search | Finds |
| --- | --- |
| `player:76561197970669109 class:scout` | That player played Scout |
| `(player:a class:medic) (player:b class:scout)` | Each with a class of their own |
| `client:yourname class:spy` | You played Spy, in a demo you recorded (with your name or SteamID) |
| `client:yourname player:x class:medic` | x played Medic in a demo you recorded |
| `client:yourname streak:>=10` | You got 10 kills or more in one life |
| `player:(class:sniper kills:>=30)` | One player played Sniper and got 30 kills or more |
| `class:sniper kills:>=30` | Someone played Sniper, and someone, maybe another player, got 30 kills or more |
| `class:spy` | Anyone played Spy |
| `-class:medic` | Nobody played Medic |

Only `class:`, `chat:`, `kill:` and the counts can go inside `player:( … )`: another field
there is a mistake, and words without a field are part of the player's name.

A class counts once it was played for more than a second. The classes are `scout`, `soldier`,
`pyro`, `demoman`, `heavy`, `engineer`, `medic`, `sniper` and `spy`; `solly`, `demo`, `engie`,
`engy` and `med` work too, in `class:` and `kill:`.

### Kills

`kill:` finds a kill a player made, by any of these:

- **Its weapon**, as the kill feed names it, by its kill icon (`kill:black_rose`), or as the game
  names the weapon (`kill:"festive knife"`). Most reskins have the kill icon of the weapon they're
  of, so their own names find them. `_` and `-` count as spaces: `kill:black_rose` is
  `kill:"black rose"`.
- **The victim's class**: `kill:medic` is a kill of a Medic.
- **`drop`**, a kill of a Medic with an ÜberCharge ready, and **`airshot`**, a kill of a player
  blast jumping, by any weapon.

| Search | Finds |
| --- | --- |
| `player:x kill:(backstab medic)` | x backstabbed a Medic |
| `kill:backstab kill:medic` | A backstab, and a Medic killed, maybe in two kills |
| `kill:(backstab drop)` | A backstab of a Medic with an ÜberCharge ready |
| `kill:taunt_spy` | The Spy's taunt kill, where `kill:(taunt spy)` is a taunt kill of a Spy |
| `client:yourname kill:airshot` | You killed a player blast jumping |

`kill:` looks into the kill's names as other fields look into theirs: `kill:knife` finds every
kill with `knife` in one of its names, and `kill:=knife` only one named `knife`, all of it. A
number, as in `kill:20`, is taken as a weapon's name, and the bar says that `kills:20` counts
kills. Kills in a match's warm-up are left out, as the scoreboard leaves them out.

### Counts

`kills:`, `deaths:`, `assists:`, `ubers:`, `headshots:`, `backstabs:` and `dominations:` are
what the scoreboard counts, as the players tab shows them. They take a number and compare as
lengths do: `kills:30` is exactly 30, `kills:>=30` 30 or more, and `ubers:2..5` from 2 to 5.

- **`airshots:`** counts a player's hits with a rocket, grenade or crossbow bolt on an enemy blast
  jumping, whether they killed or not; in a POV demo it knows only the recording player's.
  `kill:airshot` is a kill instead, by any weapon.
- **`streak:`** is the most kills a player made in one life.

`airshots:` and `streak:` leave a match's warm-up out, as the scoreboard does.

### Chat

`chat:` finds what a player said in the chat. A value in parentheses is about **one line**:

| Search | Finds |
| --- | --- |
| `player:x chat:gg` | x said gg in the chat |
| `chat:(good game)` | Someone said a line with both words |
| `chat:good chat:game` | Both words, maybe in two lines |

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
`size:..10MB` 10 MB or smaller. A range goes from the smaller value to the larger one.

## While you type

The last thing you type is taken as still being typed: a value that isn't whole yet, such as
`recorded:2026-1` on its way to `2026-10`, is left out of the search until it is, rather than
being a mistake. Anything else the search can't read, such as `recorded:2026-13`, finds nothing,
and the bar says why.

**Tab completes** the word at the cursor, from your library: the field names, then the values
the library has for them, such as file names, maps, servers, the recording players, tags,
bookmarks and the players, and for `kill:` the weapons and kill icons. Where there's one
completion, Tab takes it. Where there are several, Tab opens a list of them; the list opens only
when you ask for it, so that it doesn't cover the demos while you type:

- Tab and Shift+Tab go round the list, and Up and Down choose in it.
- Return takes the one chosen, and Escape closes the list.
- Down opens the list too, wherever the cursor is.

A player completes to their SteamID, such as `player:[U:1:10403381]`, which finds every demo of
theirs, whatever name they had in it. Their name or the start of their SteamID, in any form,
finds them in the list.

The library's other keys are in [Keyboard shortcuts](Using-Fragbook#keyboard-shortcuts).

## Picking a map or a player

The **Maps** and **Players** buttons beside the search list the maps and players of your library.
Picking one puts it into the search, as `map:=cp_process_f5` or `player:=[U:1:22202]`, in place
of the map or player the search had. **Any Map** or **Any Player**, or picking the same one
again, takes it out. In a narrow window, the buttons make room for the search, which takes the
same terms typed.

## Opening a demo from a search

A demo opened from a search for chat, kills, airshots or streaks, such as `chat:gg`,
`player:x kill:airshot` or `client:yourname streak:>=5`, opens on its timeline showing only what
the search found: the lines, the kills, the airshots, or the kills of each streak. Turning off
the **Search Matches** button above the timeline shows the rest again, with the matches marked.

A demo opened from a search for players, such as `player:[U:1:10403381]` or `class:sniper`,
shows a player it found on its players tab, rather than the one who recorded it. Where the
search names several players, it's one the first of them finds; where that's several, as with
`class:sniper`, it's the recording player if they're one, or else the one with the most points.

## Examples

| Search | Finds |
| --- | --- |
| `upward tag:scrim` | Demos on Upward you've tagged as scrims |
| `-has:played recorded:-7d` | This week's demos you haven't played yet |
| `type:stv player:76561197970669109 class:medic` | SourceTV demos where that player played Medic |
| `map:(process OR gullywash) length:>25min` | Long games on Process or Gullywash |
| `has:bookmarks folder:scrims` | Demos with bookmarks in your scrims folder |
| `server:uncletopia class:spy -class:medic` | Uncletopia games with a Spy and no Medic |
| `client:yourname kills:>=40 recorded:-30d` | Your games of 40 kills or more in the last 30 days |
| `player:(class:sniper headshots:>=15)` | One player played Sniper and got 15 headshots or more |
| `kill:(backstab drop)` | A Spy backstabbed a Medic with an ÜberCharge ready |
| `chat:(good game) type:pov` | POV demos where someone said a line with "good" and "game" |
