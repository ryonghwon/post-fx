# User guide

[Post FX](../README.md) | [Download](https://github.com/ryonghwon/post-fx/releases/latest) | [Configuration](CONFIGURATION.md)

## Install

1. Save your AE project and quit After Effects.
2. Download and open `Post-FX-0.1.0-macOS-universal.pkg`.
3. Follow the macOS installer and reopen After Effects.
4. Apply the effect from **Effect → Post FX → Post FX**.

The plugin installs for the current macOS account at:

```text
~/Library/Application Support/Adobe/Common/Plug-ins/7.0/MediaCore/Post FX/
```

## Open the samples

Extract `Post-FX-Project-0.1.0.zip` in full. Open `Post-FX-Samples.aep` and keep the adjacent `Footage` folder in place. The package includes 12 compositions, 12 character images, and 12 background images. Each composition is 1920×1080 at 24 fps and lasts five seconds.

## Adjust the three layers

| Layer | Mode | Purpose |
| --- | --- | --- |
| Character | Character Lighting | Character color, shadows, rim lighting, and skin protection |
| Background | Background Grade | Background color, contrast, and optical finishing |
| Scene - Post FX | Scene Finish | Final color and screen effects across the composition |

Choose the mode and starting Look before editing individual values. Selecting a Look again reapplies its starting settings.

Match the character's lighting to the visible light sources in the background. Preserve enough brightness and color separation to keep the character readable. Use the final adjustment layer to bring the scene together.

## Compare the result

Use **Bypass** to compare an individual effect with its input. **Output → Source** also displays the source view. To compare the entire composition, temporarily disable Post FX on all three layers. Restore the effects and choose **Composite** after inspecting an output view.

## Animate

Use AE's normal property stopwatches and keyframes. In the sample project, select a layer and press **U** to reveal animated properties. See [Sample scenes](SCENES.md) for useful playback ranges.

A fixed Seed keeps a procedural pattern reproducible. Change Seed to choose another pattern; use the effect's timing controls and keyframes to animate its behavior.

## Reset and save settings

Use AE's native effect Reset or a property's reset command. Undo and Redo can restore or reapply the change. Module Enable controls bypass their module without clearing its values.

Save reusable settings as an AE animation preset (`.ffx`). **Duplicate Light Settings** and **Duplicate Field Settings** copy values into an available unedited slot.
