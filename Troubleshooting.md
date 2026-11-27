Start with the symptom you see. Run the commands from a terminal in the
same Wayland session as Undershell.

## The editor does not open

Run `undershell msg status`. If it cannot reach Undershell and you use the
systemd user service, check its status and recent logs.

```sh
systemctl --user status --no-pager undershell.service
journalctl --user -u undershell.service -b -n 40 --no-pager
```

If the journal mentions `ConditionEnvironment=WAYLAND_DISPLAY` or a
graphical session dependency, follow the autostart section of the
[installation guide](https://github.com/EternalSelf-2328/undershell/blob/main/docs/INSTALL.md#build-from-source).
On GNOME, also check the [bundled extension setup](https://github.com/EternalSelf-2328/undershell/blob/main/docs/DESKTOP.md#gnome).

## The service runs but a widget is missing

Run `undershell msg edit-on` and open **Layers**. Check the eye toggle
beside the widget and look for its output in `undershell msg status`. If
it disappeared after a wallpaper change, check the profile listed in the
same report. Undershell can keep a [separate layout per wallpaper](https://github.com/EternalSelf-2328/undershell/blob/main/docs/WALLPAPER.md#a-layout-per-wallpaper).

## The visualizer does not react to music

1. Run `undershell msg demo-on` to test the drawing with a synthetic
   spectrum. If it still does not appear, check **Layers** first.
2. Run `undershell msg demo-off`, start playback, and run
   `undershell msg status`. Check the `audio=` field while music is playing.
3. If the demo moves but the live signal stays idle or off, check that
   playback is routed through PipeWire in the current session. On a
   WirePlumber setup, `wpctl status` lists the sinks and streams.

For missing depth, use the [Wallpaper Depth walkthrough](https://github.com/EternalSelf-2328/undershell/wiki/Wallpaper-Depth).

## Report a reproducible problem

[Open an issue](https://github.com/EternalSelf-2328/undershell/issues/new)
with the output of `undershell --version`, your distribution and
compositor, and the steps that led to the problem. Include the relevant
status or journal lines. Review them for media titles, local paths, or
other personal information before posting.
