<h1 align="center">Post FX</h1>
<p align="center">Character lighting and color finishing for After Effects.</p>
<p align="center"><a href="https://github.com/ryonghwon/post-fx/releases/latest">Download</a> | <a href="https://github.com/ryonghwon/post-fx/releases/download/v0.1.0/Post-FX-Project-0.1.0.zip">AE sample project</a> | <a href="docs/USAGE.md">User guide</a> | <a href="docs/CONFIGURATION.md">Configuration</a> | <a href="#sample-scenes">Sample scenes</a></p>

Post FX brings character lighting, shadows, color correction, and screen effects into the native After Effects effect controls. It reduces repeated finishing work when matching separately prepared characters and backgrounds. Set the light direction, adjust the balance between the lit and shaded areas, and refine the scene's color without building a new stack of effects for each shot.

The sample project includes 12 scenes with separate character and background images. Each scene uses its own lighting and color treatment, from clear daylight to warm interiors and neon backlight. Effect keyframes demonstrate how a look can change over time. This repository contains product documentation, previews, and release downloads.

![Aquarium Haze sample](docs/images/05-aquarium-haze.jpg)

## Features

- Native After Effects controls with keyframe animation.
- Exposure, contrast, saturation, temperature, tonal ranges, and split toning.
- Light Pad controls for the direction of rim lighting and character shadows.
- Backlight Shadow linked to the primary light, with separate balance and transition controls.
- Six light slots for additional rim and fill lighting.
- Skin color protection and shadow fill for skin-colored areas.
- Four spatial color fields, defocus, bloom, and screen effects.
- Character Lighting, Background Grade, and Scene Finish modes.
- Source, light, and matte views for checking the result.

## Install

Download the installer and sample project from [Releases](https://github.com/ryonghwon/post-fx/releases/latest).

| Download | Package |
| --- | --- |
| Mac with Apple Silicon or Intel processor | `Post-FX-0.1.0-macOS-universal.pkg` |
| AE project with all 12 scenes and linked images | [Post-FX-Project-0.1.0.zip](https://github.com/ryonghwon/post-fx/releases/download/v0.1.0/Post-FX-Project-0.1.0.zip) |
| File checksums | `SHA256SUMS.txt` |

Quit After Effects, run the Mac installer, and reopen After Effects. Extract the entire sample archive and open `Post-FX-Samples.aep`. Keep the `Footage` folder beside the project.

The installer places the plugin in the current user's Adobe MediaCore folder. The package requires macOS 12 or later; your installed version of After Effects may require a newer OS. The sample project was saved in AE 26.5, so AE 26.5 or later is recommended.

The Mac installer is not Developer ID signed or notarized by Apple. macOS may block a downloaded package. See the [installation guide](docs/TROUBLESHOOTING.md#mac-blocks-the-installer).

Windows can use the sample project with a compatible Windows build of Post FX installed. This release provides the Mac installer. Apple Silicon execution was checked in AE 26.5x89; Intel and Windows runtime testing are not part of this Mac release's validation.

## Finish a scene

1. Apply **Post FX** to the character layer and select **Character Lighting** in **Setup → Mode**.
2. Choose a **Look** as a starting point, then refine the controls.
3. Match **Light 1** to the background's light direction. Adjust **Backlight Shadow** and the rim width while keeping the face readable.
4. Use **Background Grade** on the background and **Scene Finish** on an adjustment layer to bring the image together.
5. Animate effect properties when needed. In the sample project, select a layer and press **U** to reveal its keyframes.

Characters and backgrounds need separate layers for independent adjustments. Post FX does not automatically extract a character from a flattened image. Use **Bypass** or **Output → Source** to compare a layer with its input, and return Output to **Composite** when finished.

## Documentation

| Guide | Contents |
| --- | --- |
| [Usage](docs/USAGE.md) | Installation, layer workflow, comparisons, animation, and resets |
| [Configuration](docs/CONFIGURATION.md) | Color controls, primary light behavior, light slots, and output views |
| [Sample scenes](docs/SCENES.md) | All 12 looks and the times at which their animated effects appear |
| [Troubleshooting](docs/TROUBLESHOOTING.md) | Installer warnings, missing effects, missing footage, and compatibility |

## Interface guides

These captures show the native AE effect controls with the Lighting group expanded. See the user guide for the complete workflow.

| Effect controls | Lighting controls |
| --- | --- |
| ![Effect controls](docs/images/effect-controls-5330c73e.png) | ![Lighting controls](docs/images/lighting-controls-5330c73e.png) |

## Sample scenes

All images below are finished renders from the included project. Open the project to inspect the separate layers and animated effects. The web previews are reduced for download size; the project keeps its original linked images.

| 01 — Underpass Blue | 02 — Rooftop Gold |
| --- | --- |
| ![Underpass Blue](docs/images/01-underpass-blue.jpg) | ![Rooftop Gold](docs/images/02-rooftop-gold.jpg) |
| Cool blue backlight and deeper character shadows. | Warm sunset light with a defined golden rim. |

| 03 — Open Air | 04 — Industrial Light |
| --- | --- |
| ![Open Air](docs/images/03-open-air.jpg) | ![Industrial Light](docs/images/04-industrial-light.jpg) |
| Clear daylight with softer contrast and fresh greens. | Green ambient light balanced against warm windows. |

| 05 — Aquarium Haze | 06 — Cafe Evening |
| --- | --- |
| ![Aquarium Haze](docs/images/05-aquarium-haze.jpg) | ![Cafe Evening](docs/images/06-cafe-evening.jpg) |
| Cyan tank lighting with controlled skin color. | Warm terracotta tones with cooler shaded areas. |

| 07 — Sky Islands | 08 — Monochrome Signal |
| --- | --- |
| ![Sky Islands](docs/images/07-sky-islands.jpg) | ![Monochrome Signal](docs/images/08-monochrome-signal.jpg) |
| Cold mountain light with warmer character highlights. | A monochrome finish with animated signal interruptions. |

| 09 — City Lounge | 10 — Conservatory Day |
| --- | --- |
| ![City Lounge](docs/images/09-city-lounge.jpg) | ![Conservatory Day](docs/images/10-conservatory-day.jpg) |
| Amber interior light balanced against a blue evening sky. | Golden greenhouse light with patterned foliage shadows. |

| 11 — Gallery Light | 12 — Night Venue |
| --- | --- |
| ![Gallery Light](docs/images/11-gallery-light.jpg) | ![Night Venue](docs/images/12-night-venue.jpg) |
| Bright ivory tones and restrained contrast. | Violet and blue stage lighting with deeper shadows. |

