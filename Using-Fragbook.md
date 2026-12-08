## The library

The library is every demo of your demo folders, in one list that you can search and sort.

- **It keeps up to date**: Fragbook watches the folders, so a demo TF2 records shows up, and one
  you rename, move or delete outside Fragbook changes or goes.
- **A folder that's missing**, such as one on a drive that isn't mounted, keeps its demos in the
  library, hidden, until it's back.
- **Sort**, in the header bar, sorts by **Recorded** (the newest first, to start), **File size**,
  **File name**, **Map name**, **Number of bookmarks** or **Playback time**. Names sort without
  regard to case or accents, and with their numbers in order, so `demo2` comes before `demo10`
  and `koth_product_rc8` before `koth_product_rc10`.
- **The search**, and the **Maps** and **Players** buttons beside it, narrow the list down: see
  [Search syntax](Search-syntax).
- **Selecting demos**: tick the checkboxes on their rows, or press `Ctrl+A` for all of them (see
  [Keyboard shortcuts](#keyboard-shortcuts)). The bar at the bottom then has **Tags…**, **Mark**
  (as played or unplayed) and **Delete…**; in a narrow window, they're under **Actions**.

To open a single `.dem` file from the command line, run `fragbook-*/bin/fragbook demo.dem` where
you unpacked the release. If you installed it into `~/.local` (see the README's
[Installation](https://github.com/dachshund7/fragbook#installation)), `fragbook demo.dem` works
too while `~/.local/bin` is on your `PATH`, and your file manager opens `.dem` files with
Fragbook.

## A demo's details

Click a demo in the library to open its page. The header has the map's picture, the player who
recorded the demo, the server, when it was recorded, its size and how long it plays, whether
you've played it, and its tags. Its buttons rename the demo, show it in its folder, delete it and
play it. **Play Options**, the menu beside the play button, also marks it as played or unplayed,
and [records a clip](Recording-a-clip) of it.

### Players

The players tab has each team's scoreboard, rebuilt from everything the demo holds: a SourceTV
demo has every stat, and a POV demo keeps the players out of view up to date.

- Click a column's header (**Name**, **Score**, **K**, **A** or **D**) to sort both teams by it,
  and click it again to reverse the order. Ties are sorted by score, then by name.
- Click a player for how long they played each class, their scoreboard for each round and for
  the match, a link to their Steam profile, and **Copy SteamID**, which copies their 64-bit
  SteamID.

### Bookmarks

The bookmarks tab lists the demo's bookmarks, with the killstreaks TF2 marked in it, from the
`.json` file beside the demo.

- **Add Bookmark…** adds one at the tick you give it. A bookmark can be edited or deleted, and a
  killstreak deleted.
- The record button on a row [records a clip](Recording-a-clip) of that moment.
- A change is made to the `.json` file as it is when Fragbook saves it, so bookmarks that TF2 or
  another Fragbook window added meanwhile stay.

The library's bookmark counts, and its sort by **Number of bookmarks**, count only bookmarks,
not killstreaks, as the search does (see [Search syntax](Search-syntax#fields)).

### Timeline

The timeline lists what happened in the match, in order.

- **The categories menu** shows or hides **Killfeed**, **Killstreaks**, **Captures**, **Chat**,
  **Player joins** (joins, leaves, team changes and name changes), **Rounds and pauses**,
  **Airshots** and **Ubers**. Its button says how many show, as **All Categories**, or **Show**
  in a narrow window.
- **All Players**: pick one or more players, listed by team with the class they played most, to
  see only their highlights. A long list has a search. Click **All Players** in the list to see
  everyone again.
- **Search the timeline** (`Ctrl+F`) finds the highlights with every word you type: in players'
  names, chat, capture points' names, and for a kill, its weapon (by the names `kill:` takes) and
  its victim's class. It takes words only; the library's fields and operators don't apply.
- **Search Matches** shows only what the library's search found, when you opened the demo from
  one: see [Opening a demo from a search](Search-syntax#opening-a-demo-from-a-search).
- **Record Clip…**, in a highlight's menu or by right-clicking it,
  [records a clip](Recording-a-clip) of it.
- **Reset Filters**, when the filters leave nothing to show, shows every category and player
  again, and clears the search.

## Play history

Fragbook keeps a history of the demos you've played from it:

- Playing a demo over RCON adds a play once TF2 says the demo started.
- Copying its `playdemo` command adds one too, as Fragbook can't tell whether you ran it.
- **Mark as Played** and **Mark as Unplayed**, in **Play Options** or, for a selection, under
  **Mark** in the library, set it by hand.

The history knows a demo by its content, so a demo keeps its plays when you rename or move it.
`has:played` finds the demos you've played, and `-has:played` the others.

## Keyboard shortcuts

In the library:

| Key | What it does |
| --- | --- |
| `Ctrl+F` | Puts the cursor in the search |
| `Ctrl+A` | Selects every listed demo; while the search has text that isn't all selected, the first press selects that instead |
| `Delete` | Deletes the selected demos, unless it would delete part of the search's text |
| `Escape` | Closes the search's completions or a menu, or else clears the selection |

The search's own keys, for its completions, are in [While you type](Search-syntax#while-you-type).

On a demo's page, `Ctrl+F` puts the cursor in the timeline's search while the timeline shows.
