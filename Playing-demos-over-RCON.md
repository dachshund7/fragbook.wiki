Fragbook can play a demo in a running TF2 with one click. It does that over RCON, TF2's remote
console: Fragbook connects to TF2 on your computer and sends it the same `playdemo` command you'd
type in TF2's console.

## What Fragbook sends

Only two commands:

- `echo ping`, every 5 seconds, to see whether TF2 is running. The network icon in the header bar
  shows what it found: click it for the status and, after a failure, the reason.
- `playdemo "<path of the demo>"`, when you click **Play demo (RCON)**. TF2 answers as soon as it
  has opened the demo, and Fragbook records the play in its history only once TF2 says it started.

While TF2 runs, Fragbook also pauses its background analysis, so that reading demos doesn't take
the CPU from the game. It resumes once TF2 has stopped answering for three pings in a row, so that
a single missed one, as while a map loads, doesn't resume it at the worst moment.

## Setting it up

TF2 only listens for RCON when it's started with the right launch options.

1. In Fragbook, open **Set Up RCON**, in the main menu (or from the network icon, after a
   connection error).
2. Copy the launch options it shows.
3. Click **Open TF2 Properties**, which opens TF2's properties in Steam, and paste the launch
   options into **Launch Options** (after any you have already).
4. Start TF2, or restart it if it's running: Steam passes launch options only when the game
   starts.
5. Back in Fragbook, click **Test Connection**. It should say "Success! Fragbook can control TF2.",
   and the network icon turns green.

The launch options are:

```
-usercon +rcon_password <your password> +ip 0.0.0.0 +hostport 27969 +net_start
```

- `-usercon` lets TF2 accept RCON commands at all.
- `+rcon_password <your password>` is the password Fragbook logs in with. Fragbook made a random
  one on its first launch, or took DemoMan's if you imported DemoMan's settings. You can change it
  in Fragbook's settings; then copy the launch options again, and restart TF2 with them.
- `+ip 0.0.0.0 +hostport 27969 +net_start` start TF2's networking on port 27969, where Fragbook
  connects to it on your own computer.

`+ip 0.0.0.0` makes TF2 listen on every network your computer is on, so other computers there could
try to connect too. They'd need the password, and TF2 bans an address after a few wrong ones, but
if your computer can be reached from the internet directly, rather than through a router, keep
port 27969 closed in its firewall.

## The RCON status

| Status | What it means |
| --- | --- |
| unknown | Fragbook hasn't heard from TF2 yet, as just after it starts |
| connected | TF2 answers: **Play demo (RCON)** plays the demo in it |
| connection error | TF2 didn't answer; the reason says why |

For a connection error:

- **Connection refused**: TF2 isn't running, or it was started without the launch options.
  Check that they're in TF2's Launch Options, and restart TF2.
- **A password error**: the password in Fragbook's settings isn't the one TF2 was started with.
  Copy the launch options again from Set Up RCON, put them in TF2's Launch Options in place of the
  old ones, and restart TF2.
- **No answer for a while**: TF2 answers RCON between frames, so while it loads a map it can take
  some seconds. Fragbook waits up to 30 seconds for an answer.

## Without RCON

**Play Options**, the menu beside the play button, has **Copy playdemo command**, which copies the
command for the demo instead. Paste it into TF2's console, which you can turn on in TF2's options
(Keyboard → Advanced → Enable developer console). The play button keeps the option you chose
last. A copied command is recorded as a play too, as Fragbook can't tell whether you ran it.

TF2's console can't play every path: not one with a `"` or a line break in it, nor one longer than
499 bytes. Fragbook says so rather than sending a command TF2 would ignore; renaming the demo, or
moving it to a shorter path, fixes it.
