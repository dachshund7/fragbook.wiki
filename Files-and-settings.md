## Settings

**Settings**, in the main menu, has:

- **Style**: **Follow System**, **Light** or **Dark**.
- **RCON password**: the password Fragbook logs in to TF2 with. The button beside it, **Generate
  Random Password**, makes a new one. See
  [What the launch options do](Playing-demos-over-RCON#what-the-launch-options-do) for what a
  password can have in it, and how to give TF2 a new one.
- **Skip trash**: delete demos for good, rather than moving them to the trash.
- **Analyze demos in the background**: see [Background analysis](#background-analysis).
- **Demo Folders**: the folders of your library. Each needs a label and a full path, neither the
  same as another folder's, such as
  `/home/you/.local/share/Steam/steamapps/common/Team Fortress 2/tf/demos`.

## Background analysis

With **Analyze demos in the background** on, Fragbook reads the demos of your folders ahead of
time, the newest first, at a low priority. Their details pages then open at once, and searches
about players, such as `player:`, `class:` or `kill:`, know about them (see
[Players](Search-syntax#players)).

While TF2 runs with RCON set up, the analysis pauses, so that it doesn't take the CPU from the
game: see [Pausing background analysis](Playing-demos-over-RCON#pausing-background-analysis).

With it off, Fragbook reads a demo when you open its details page, and keeps what it found, for
the page and for searches.

## Where Fragbook keeps its files

| File | What it holds |
| --- | --- |
| `~/.config/fragbook/settings.json` | The settings, with the demo folders and the RCON password. Only your user account can read it. |
| `~/.local/share/fragbook/library.db` | The library: each demo, and what searches need of it. Fragbook makes it again if it's gone. |
| `~/.local/share/fragbook/plays.db` | The play history, and `plays.db.bak` beside it, a copy made each time Fragbook starts |
| `~/.local/share/fragbook/clip-restore.json` | TF2's settings from before a clip, until Fragbook has put them back (see [Recording a clip](Recording-a-clip#what-it-changes-in-tf2)) |
| `~/.local/share/fragbook/logs/` | Logs |
| `~/.cache/fragbook/` | The demos Fragbook has read, so that it needn't read them again. It's made again if it's gone. |
| `<demo>.json`, beside each `.dem` | The demo's tags, bookmarks and killstreaks, which TF2 and DemoMan read and write too |
| `~/Videos/Fragbook/` | Clips, in your Videos folder if your desktop names another one |

`XDG_CONFIG_HOME`, `XDG_DATA_HOME` and `XDG_CACHE_HOME`, when they're set, take the place of
`~/.config`, `~/.local/share` and `~/.cache`.

> [!IMPORTANT]
> `plays.db` is the one file Fragbook can't make again. To back Fragbook up, or move it to
> another computer, copy `plays.db` and `settings.json`, and keep the `.json` files with your
> demos.

Fragbook doesn't lose what `settings.json` holds without keeping a copy. A setting it can't read
is reset only once the file is copied aside, as `settings.json.invalid-…`, and a file that isn't
JSON at all is moved aside, as `settings.json.corrupt-…`, before the settings start over.

## Coming from DemoMan

Fragbook is a fork of [DemoMan](https://github.com/DemomanApp/DemoMan), rewritten as a native
GTK 4 and libadwaita app.

On its first launch, if DemoMan is installed, Fragbook offers to import its settings: the demo
folders with their labels, the RCON password, **Skip trash**, the play button's option (RCON or
copying the command) and background analysis. It reads them from a copy of DemoMan's storage
(`~/.local/share/com.demomanapp.demoman/localstorage/tauri_localhost_0.localstorage`), and
changes nothing of DemoMan's. If it imports nothing, it adds TF2's own `tf/demos` folder, if
Steam has TF2.

Fragbook keeps its settings, library and caches apart from DemoMan's, so the two can be used side
by side. Tags and bookmarks are in the `.json` file beside each demo, which both apps read and
write, so both see the same ones.

Two things change:

- **TF2's launch options**: replace DemoMan's with Fragbook's, as step 3 of
  [Setting it up](Playing-demos-over-RCON#setting-it-up) says.
- **The search**: Fragbook's replaces DemoMan's. `!tag:scrim` is now `-tag:scrim`, `event:` is
  `bookmark:`, and `has:events` is `has:bookmarks`, which leaves out TF2's killstreaks; see
  [Search syntax](Search-syntax).
