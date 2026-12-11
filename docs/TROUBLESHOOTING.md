# Troubleshooting

[Post FX](../README.md) | [User guide](USAGE.md)

## Mac blocks the installer

The current installer is not Developer ID signed or notarized by Apple. Downloading it from GitHub does not change that status, and renaming the file does not remove the signing requirement.

Confirm that the package came from this repository's [Releases](https://github.com/ryonghwon/post-fx/releases/latest). The included `SHA256SUMS.txt` can be used to check downloaded files. For macOS's supported approval process, refer to [Apple's guidance on opening apps](https://support.apple.com/en-us/102445).

## Post FX does not appear in AE

Quit AE before installing, then restart it. Check that the plugin is present in the current account's Adobe MediaCore folder. If AE reports a missing effect when opening the sample, the plugin has not loaded successfully in that environment.

The Mac package cannot install the Windows plugin. Windows requires its own compatible build.

## The project reports missing footage

Extract the complete archive. Keep `Post-FX-Samples.aep` and its `Footage` folder together. If the files were moved independently, use AE's missing-footage replacement command to locate the collected images.

## A character looks too dark

Check Light 1's direction and Backlight Shadow before increasing global brightness. Refine Shadow Transition and Light Balance, then use Skin Shadow Fill for skin-colored regions. Check the final Scene Finish adjustment layer as well as the character effect.

## The rim is too thick or too soft

Rim Width is measured in source-layer pixels. Check layer Scale and adjust Width, Edge Softness, and Glow together. Avoid increasing intensity to compensate for a mismatched direction.

## The project opens differently on another computer

Use AE 26.5 or later for the included project and install a compatible Post FX build for that operating system. This release's runtime validation was performed on Apple Silicon. The archive includes its linked images; keep the full folder together when transferring it.
