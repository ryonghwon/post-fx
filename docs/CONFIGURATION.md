# Configuration

[Post FX](../README.md) | [User guide](USAGE.md)

## Control groups

| Group | Main controls |
| --- | --- |
| Setup | Mode, Look, and Bypass |
| Color | Brightness, exposure, contrast, saturation, temperature, tonal range, split toning, and skin color protection |
| Lighting | Subject lighting and shadows, plus Light 1 through Light 6 |
| Color Fields | Up to four spatial color fields |
| Optics | Defocus and Bloom |
| Effects | Glitch, atmosphere, distortion, and finishing effects |
| Output | Composite, source, light, and matte inspection views |

## Primary light and shadows

**Light 1** is the common direction reference for character shading and the primary rim light.

- In **Parallel** mode, Direction sets the incoming light direction. The Light Pad edits that direction.
- In **Point** mode, the direction from Shading Center to Light Position controls the body gradient. Rim lighting continues to use the point light's position.
- When Light Position and Shading Center coincide, the stored Direction is used.
- **Backlight Shadow** controls how strongly the side opposite the light is darkened.
- **Light Balance**, **Shadow Transition**, and **Shading Center** control the gradient's distribution.
- **Directional Shading** remains an additional advanced strength control. It uses the same shadow mask.

Light 2 through Light 6 add rim or fill lighting without changing the body's primary shadow direction. Disabling Light 1 turns off its rim and fill contribution while retaining its direction as the shading reference. Disabling **Enable Lighting** bypasses character shading and all light contributions.

## Preserve skin and edges

**Skin Shadow Fill** reduces darkening in skin-colored regions inside the same shadow mask. **Skin Color Protection** limits color shifts. These controls use color information and do not detect faces or create new facial geometry.

Rim Width uses source-layer pixels, so layer Scale affects its visible thickness. For a crisp drawn edge, start with low Edge Softness and Glow, then increase them only as needed. Match the direction to the scene before increasing intensity.

## Independent layers

Use separate character and background layers to adjust them independently. A flattened image can receive an overall grade, but it needs a separately prepared mask or matte for isolated character lighting. Automatic subject segmentation is not included.

## Validation scope

The release uses Post FX 0.1.0, internal build 3. The tested environment was Apple M1, macOS 26.5.1, and After Effects 26.5x89.

The recorded checks cover native Reset, Undo and Redo, the shared lighting cases, and pixel comparison of all 12 scenes with the previous build. The performance revision preserved those rendered results. The package contains arm64 and x86_64 binaries; execution on an Intel Mac or Windows PC was not part of this Mac validation.
