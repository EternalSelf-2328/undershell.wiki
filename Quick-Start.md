Install Undershell, open the widget gallery, and check that your layout
survives closing the editor.

## Install and start

1. Check your compositor in the [requirements](https://github.com/EternalSelf-2328/undershell/blob/main/docs/INSTALL.md#requirements).
   On GNOME, follow the [extension instructions](https://github.com/EternalSelf-2328/undershell/blob/main/docs/DESKTOP.md#gnome).
2. Pick the package for your distribution from the [latest release](https://github.com/EternalSelf-2328/undershell/releases/latest).
   The [installation guide](https://github.com/EternalSelf-2328/undershell/blob/main/docs/INSTALL.md#install)
   explains which package to choose and how to build from source.
3. Start Undershell using the method in the installation guide. If your
   package installed the systemd user service, run these commands from a
   terminal in your graphical session.

   ```sh
   systemctl --user start undershell.service
   undershell msg status
   ```

   A status report starting with `media:` and `widgets=` confirms that the
   client reached the running instance. Use [Troubleshooting](https://github.com/EternalSelf-2328/undershell/wiki/Troubleshooting)
   if the service or status command fails.

## Add a clock

1. Run `undershell msg gallery` and choose a clock.
2. Select the clock on the desktop. Drag it to move it, and drag one of its
   corners to resize it. Use the inspector to change its face or colors.
3. Press **Esc** to leave the editor. The clock stays on the desktop.
   Open the editor again with `undershell msg edit-on` to keep arranging it.

## Preview a visualizer

Add a visualizer from the gallery. After leaving the editor, use
`undershell msg demo-on` to see it move with a synthetic spectrum. When
you're ready to use live audio, run `undershell msg demo-off` and play
music through PipeWire.

Once you have a layout you like, follow [Your First Scene](https://github.com/EternalSelf-2328/undershell/wiki/Your-First-Scene)
or browse the [full widget catalog](https://github.com/EternalSelf-2328/undershell/blob/main/docs/WIDGETS.md).
