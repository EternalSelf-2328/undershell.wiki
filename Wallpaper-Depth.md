Use a still wallpaper with a clear foreground subject, such as a tree
or a person. Place a widget across the edge of the subject so the effect
is easy to see.

## Set up the depth model

1. Start Undershell with a build that includes the ONNX Runtime depth
   helper. The [depth model guide](https://github.com/EternalSelf-2328/undershell/blob/main/docs/WALLPAPER.md#where-the-depth-comes-from)
   explains the build and package requirements.
2. Run `undershell msg status`. If the depth model is missing, choose
   **Download the depth model** in the inspector or run
   `undershell msg depth-model`. The download is about 95 MB.
3. Check `undershell msg status` again after the download and processing.
   Wait for the model to report `ready` and check that the widget's line
   shows a depth map ID in `depth=`.

## Place a widget behind the subject

1. Open the editor with `undershell msg edit-on` and select the widget.
2. Enable depth for the widget, then adjust **Depth plane** while watching
   the edge of the subject. Lower values move the widget farther back.
   Higher values bring it forward. At 0 the widget uses the default
   plane shared by the layout.
3. Leave the editor and check the result. You should see the part of the
   widget outside the subject while the overlapping part disappears
   behind it.

If the mask cuts into the subject or leaves a halo, open the
[depth brush](https://github.com/EternalSelf-2328/undershell/blob/main/docs/WALLPAPER.md#fixing-the-depth-by-hand).
The tinted preview shows what will cover the selected widget. Corrections
are saved per wallpaper and apply to the other widgets on it.

## If depth is unavailable

- For a video or a moving Wallpaper Engine scene, switch to a still
  wallpaper. Undershell locks the depth controls on moving wallpapers.
- If the model is ready but the mask comes from the wrong image, check
  the wallpaper source and fill mode in `undershell msg status`. Follow
  the [wallpaper integration guide](https://github.com/EternalSelf-2328/undershell/blob/main/docs/DESKTOP.md#without-noctalia-kde-plasma-and-others)
  for your desktop, then run `undershell msg wallpaper-check`.
