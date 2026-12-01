The library's rows, and a demo's details page beside its name, show a picture of the demo's map.
Fragbook has about 270 of them, which came from DemoMan. A map without one shows "No thumbnail
available." instead, and on the details page a **Contribute** button that links here. To add
one:

1. **Take a screenshot** of the map in TF2, at a spot that shows which map it is: a well-known
   building, a landmark, the view from a spawn. Hide the HUD and the weapon if you can, as in a
   demo or on a local server.
2. **Make it 320×180 pixels**, a PNG. Crop it to 16:9 first, so that it isn't stretched. With
   ImageMagick, for instance:

   ```sh
   magick screenshot.jpg -resize 320x180^ -gravity center -extent 320x180 cp_process.png
   ```

3. **Name it after the map**, in lowercase, without the version at its end: `cp_process.png` for
   `cp_process_f12`, `pl_upward.png` for `pl_upward_f`. Fragbook looks for the map's whole name
   first, then drops the parts after its last underscores one by one, so one picture covers every
   version of a map. A variant that looks different, such as `cp_ambush_event`, can have one of its
   own.
4. **Add it to the repository**: fork [fragbook](https://github.com/dachshund7/fragbook), add the
   PNG to `crates/assets/map_thumbnails/`, and open a pull request. If you'd rather not use git,
   [open an issue](https://github.com/dachshund7/fragbook/issues) with the picture and the map's
   name attached, and it'll be added for you.

To see it before sending it, build Fragbook with it (`cargo run -p fragbook-gtk -- demo.dem` with
a demo on that map; see the README's Building section). The pictures are built into the app, so a
new one shows only in a new build.

A picture is taken if it's a 320×180 PNG with the map's name, shows the map clearly, and is of a
map people play: an official map, or a community one that servers run.
