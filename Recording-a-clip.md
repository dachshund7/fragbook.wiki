Fragbook can record part of a demo to an MP4 video. TF2 plays the demo and records the clip at 60
frames a second, and Fragbook makes the frames into a video in your Videos folder, in
`~/Videos/Fragbook`.

## What it needs

- **TF2 running, with RCON**: Fragbook tells TF2 what to play and record over RCON, as the Play
  button does. See [Playing demos over RCON](Playing-demos-over-RCON) to set it up; the network
  icon in the header bar turns green once it works.
- **ffmpeg, with libx264**, on your `PATH`. To check, run
  `ffmpeg -hide_banner -encoders | grep libx264`, which should print a line. Ubuntu's and Debian's
  `ffmpeg` have it; Fedora's `ffmpeg-free` doesn't, but RPM Fusion's `ffmpeg` does.
- **TF2's volume above 0**, as the clip's sound is what TF2 plays.
- **Some memory free**: the frames wait in RAM, in `/dev/shm`, until ffmpeg takes them, a few at a
  time, about 50 MB at 1080p and 200 MB at 4K.

## Recording one

Open the demo, and start from what you want to record:

- **A bookmark**: the record button on its row, on the Bookmarks tab. The clip starts 10 seconds
  before it, as TF2 adds a bookmark after the moment, and ends 2 seconds after.
- **A highlight of the timeline**: **Record Clip…** in the row's menu, or by right-clicking it.
  A kill's clip starts 5 seconds before it and ends 3 seconds after; another highlight's starts
  10 seconds before and ends 2 seconds after.
- **Anything else**: **Record Clip…** in Play Options, the menu beside the play button, which
  starts with the first 10 seconds of the demo that can be recorded, from 4 seconds in.

The dialog then has:

- **Start tick** and **End tick**, which you can change, with the clip's length beside them. A
  clip starts 4 seconds into the demo at the earliest, once TF2 has loaded it, ends before the
  demo does, and is at most 2 minutes 46 seconds long.
- **Resolution**: **TF2's window size**, or **1080p** or **720p**, which scale the video down to
  that height, for a smaller file. TF2 records at its window's size either way, so a smaller
  resolution doesn't record faster. The dialog keeps the one you picked for next time.
- **Follow**, in a SourceTV demo: **SourceTV's camera**, as it went in the match, or a player,
  whose view the clip shows. At first it's the highlight's player, or else the one the Players
  tab shows. A name with a `"`, a `;` or a line break can't be followed, as TF2's command for it
  can't take one.

Click **Record**. TF2 loads the demo and skips to just before the clip, and the demo's page says
how it goes: **Skipping ahead…**, **Recording…** with how much is done, then **Saving the
clip…**, with a button to cancel. Once the clip is saved, a message says so, with **Show in
Folder**.

## While it records

- **TF2 is slower than the demo.** It writes every frame as an image, uncompressed: at 4K, it
  writes about 13 frames a second, so each second of the clip takes 4 to 5 seconds to record.
- **Keep TF2 in front**, as it records slowly while it isn't focused. Fragbook says so when that
  will happen; entering `engine_no_focus_sleep 0` in TF2's console stops it.
- **TF2 may freeze for a moment** now and then, as Fragbook stops it while frames wait for
  ffmpeg. The clip doesn't change: the game's clock moves only as frames are drawn.
- **Leave TF2's window as it is**: a recording stops if the window changes size. TF2 writes no
  frames while its console is open, so leave that closed too.
- Fragbook doesn't play demos over RCON meanwhile, and the demo can't be renamed or deleted, as
  TF2 plays it from its path.

At the clip's end, TF2 leaves the demo, and Fragbook puts back the settings it changed.

## The clip

- **The file**: an MP4, H.264 video with AAC sound, at 60 frames a second, named after the demo
  and the clip's start tick, as `match-1333.mp4`, in `Fragbook` in your Videos folder. A name
  already taken gets a number, as `match-1333 (2).mp4`: a clip never replaces a file.
- **The picture** is what TF2 draws, HUD and all. A POV demo's clip shows the recording player's
  view, and a SourceTV demo's shows SourceTV's camera or the player it follows, in first person.
  The panel of the player's items that a spectator sees is hidden.
- **The sound** is made as loud as other videos are, whatever TF2's volume was.

## What it changes in TF2

Fragbook reads a few of TF2's settings before a recording, and changes some of them for it:
`host_framerate`, which fixes the frame rate, `snd_mute_losefocus`, so that TF2's sound plays
in the background, `cl_spec_carrieditems`, which hides the panel of a spectated player's items,
and for a clip that follows a player, `spec_autodirector`. To unmute TF2, it first takes it off
the server or demo it's on with `disconnect`, as TF2 refuses that setting there.
[Playing demos over RCON](Playing-demos-over-RCON#what-fragbook-sends) lists the commands.

However a recording ends, canceled, failed or finished, Fragbook puts the settings back. It keeps
a note of them in its data folder first, so that if it or TF2 closes before it could, it puts
them back once TF2 answers over RCON again. If Fragbook crashes while it records, a small helper
it started lets TF2 go on.

In TF2's `tf` folder, Fragbook adds `fragbook-clips`, a link to the folder in `/dev/shm` where
the frames wait, as TF2 writes movies only under `tf`. A clip that follows a player also uses
`cfg/fragbook-camera.cfg`, which Fragbook deletes afterwards.

## When it fails

Fragbook says why, as "Could not record the clip: …", or in the dialog if it couldn't start.

| Message | What to do |
| --- | --- |
| RCON connection required | Start TF2 with the launch options from Set Up RCON |
| ffmpeg isn't installed | Install ffmpeg (see [What it needs](#what-it-needs)) |
| ffmpeg can't encode H.264: it lacks libx264 | Install an ffmpeg that has libx264 |
| TF2's volume is 0, so the clip would have no sound | Turn TF2's volume up |
| there isn't enough room in /dev/shm for the frames | Close some programs to free memory |
| TF2's window changed size | Record again, without resizing TF2's window |
| TF2 stopped writing frames, after … of … | Close TF2's console if it's open, and record again |
| no TF2 is playing the demo | TF2 didn't open the demo within a minute: check that it's running and not waiting on a dialog |
| TF2 quit | Start TF2, and record again |
