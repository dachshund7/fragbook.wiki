Fragbook can play a demo in a running TF2 with one click, and record a clip of it. It does that
over RCON, TF2's remote console: Fragbook connects to TF2 on your computer and sends it the same
commands you'd type in TF2's console, such as `playdemo`.

## What Fragbook sends

- `echo ping`, every 5 seconds, to see whether TF2 is running. The network icon in the header bar
  shows what it found: click it for the status and, after a failure, the reason.
- `echo test`, when you click **Test Connection** in Set Up RCON.
- `playdemo "<path of the demo>"`, when you click **Play demo (RCON)**. TF2 answers as soon as it
  has opened the demo, and Fragbook records the play in its history only once TF2 says it started.
- The commands of a clip, when you [record one](Recording-a-clip). Fragbook reads six of TF2's
  settings (`host_framerate`, `snd_mute_losefocus`, `engine_no_focus_sleep`, `volume`,
  `spec_autodirector` and `cl_spec_carrieditems`), and plays the demo with a `.vdm` file that
  skips to the clip, records it with `startmovie` at a fixed `host_framerate`, and stops. If TF2
  mutes its sound while it's in the background, Fragbook turns that off for the recording, after
  a `disconnect`, as TF2 takes that setting only while it isn't on a server or playing a demo.
  However the clip ends, Fragbook puts back the settings it changed; if it or TF2 closed first,
  it puts them back once TF2 answers again.

When TF2 refuses the password, Fragbook doesn't try it again while that TF2 runs, as TF2 blocks
an address that fails 5 logins (see [Setting it up](#setting-it-up)). It checks every 5 seconds
whether TF2 still runs, without logging in, and tries again once you change the password, once
TF2 restarts, or once **Test Connection** gets in with it.

While TF2 runs, Fragbook also pauses its background analysis, so that reading demos doesn't take
the CPU from the game. TF2 counts as running from the first ping it answers, even one that refuses
the password, until three pings in a row fail, so that a single missed one, as while a map loads,
doesn't resume the analysis at the worst moment. When Fragbook starts, the analysis waits for the
first ping, and starts at once if TF2 doesn't answer it.

## Setting it up

TF2 only listens for RCON when it's started with the right launch options.

1. In Fragbook, open **Set Up RCON**, in the main menu (or from the network icon, after a
   connection error).
2. Copy the launch options it shows.
3. Click **Open TF2 Properties**, which opens TF2's properties in Steam, and paste the launch
   options into **Launch Options** (after any you have already). If you used DemoMan, replace the
   launch options it gave you, which lack `+sv_rcon_whitelist_address 127.0.0.1`.
4. Start TF2, or restart it if it's running: Steam passes launch options only when the game
   starts.
5. Back in Fragbook, click **Test Connection**. It should say "Success! Fragbook can control TF2.",
   and the network icon turns green.

The launch options are:

```
-usercon +rcon_password <your password> +sv_rcon_whitelist_address 127.0.0.1 +ip 0.0.0.0 +hostport 27969 +net_start
```

- `-usercon` lets TF2 accept RCON commands at all.
- `+rcon_password <your password>` is the password Fragbook logs in with. Fragbook made a random
  one on its first launch, or took DemoMan's if you imported DemoMan's settings. You can change it
  in Fragbook's settings; then copy the launch options again, and restart TF2 with them.
- `+sv_rcon_whitelist_address 127.0.0.1` exempts your own computer from TF2's ban on failed
  logins. Without it, an address that fails 5 logins, as with a mistyped password in Fragbook or
  another RCON tool, is blocked until TF2 restarts, and its logins with the right password are
  refused too, for every tool on that computer.
- `+ip 0.0.0.0 +hostport 27969 +net_start` start TF2's networking on port 27969, where Fragbook
  connects to it on your own computer.

`+ip 0.0.0.0` makes TF2 listen on every network your computer is on, so other computers there could
try to connect too. They'd need the password, and TF2 still bans their addresses after a few wrong
ones, but if your computer can be reached from the internet directly, rather than through a
router, keep port 27969 closed in its firewall.

## The RCON status

| Status | What it means |
| --- | --- |
| unknown | Fragbook hasn't heard from TF2 yet, as just after it starts |
| connected | TF2 answers: **Play demo (RCON)** plays the demo in it |
| connection error | TF2 didn't answer; the reason says why |

For a connection error:

- **Connection refused**: TF2 isn't running, or it was started without the launch options.
  Check that they're in TF2's Launch Options, and restart TF2.
- **TF2 refused the password**: the password in Fragbook's settings isn't the one TF2 was started
  with. Copy the launch options again from Set Up RCON, put them in TF2's Launch Options in place
  of the old ones, and restart TF2. Or, to keep TF2 running, enter `rcon_password <your password>`
  in its console, with the password from Fragbook's settings, and click **Test Connection**.
- **TF2 blocks RCON from this computer after failed logins**: TF2 was started without
  `+sv_rcon_whitelist_address 127.0.0.1`, and too many logins failed. Restart TF2, or enter
  `removeip 127.0.0.1` in its console, then fix the password as above, and add the launch options
  Set Up RCON gives, so that it doesn't happen again.
- **TF2 didn't answer within 30 s**: TF2 answers RCON between frames, so while it loads a map it
  can take some seconds. Fragbook waits up to 30 seconds for an answer.

## Without RCON

**Play Options**, the menu beside the play button, has **Copy playdemo command**, which copies the
command for the demo instead. Paste it into TF2's console, which you can turn on in TF2's options
(Keyboard → Advanced → Enable developer console). The play button keeps the option you chose
last. A copied command is recorded as a play too, as Fragbook can't tell whether you ran it.
Recording a clip needs RCON.

TF2's console can't play every path: not one with a `"` or a line break in it, nor one longer than
499 bytes. Fragbook says so rather than sending a command TF2 would ignore; renaming the demo, or
moving it to a shorter path, fixes it.
