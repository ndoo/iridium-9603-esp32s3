# Iridium 9603 ESP32S3

A basic and incomplete portable Iridium Short Burst Data (SBD) communicator.

## Images

![top](https://ndoo.github.io/iridium-9603-esp32s3/top.png)
![bottom](https://ndoo.github.io/iridium-9603-esp32s3/bottom.png)

Rendered with [kicad-render](https://github.com/linalinn/kicad-render)

## Libraries

### Iridium 9603 modem

The 9603 modem (U4) comes from the [Iridium Modules KiCad library](https://github.com/ndoo/iridium-kicad-lib), release [v0.3.0](https://github.com/ndoo/iridium-kicad-lib/releases/tag/v0.3.0). It is not included in this repository, so install it before opening the project:

1. Download `Iridium_Modules-kicad-lib.zip` from the release and extract it to a folder of your choice.
2. **Symbol**: in KiCad, Preferences > Manage Symbol Libraries, add `Iridium_Modules.kicad_sym` with the nickname `Iridium_Modules`.
3. **Footprint**: Preferences > Manage Footprint Libraries, add `Iridium_Modules.pretty` with the nickname `Iridium_Modules`.
4. **3D model**: Preferences > Configure Paths, set `IRIDIUM_MODULES_3DMODEL_DIR` to the extracted folder.

### Project libraries

The other project libraries are in `libs/` and load through the project's own library tables.

### Font

The schematic and board text use the [Raveo](https://github.com/jakubfoglar/raveo) font family. Install it system-wide before opening the project, otherwise KiCad substitutes another font and the text layout changes.
