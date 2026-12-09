# TOTEM-PINKY_CRUSH

<img width="1019" height="372" alt="TOTEM_PINKY-CRUSH" src="https://github.com/user-attachments/assets/7fa080b6-6b81-447a-aad4-fea51a116045" />


TOTEM-PINKY_CRUSH is a modified version of [GEIGEIGEIST's TOTEM](https://github.com/GEIGEIGEIST/TOTEM), featuring a redesigned layout with the pinky-finger keys removed.

You can use either the original TOTEM PCB or a custom PCB that will be provided separately. Case files will also be added to the `case/` directory.

## Firmware

Three firmware configurations are available:

- **Default Mode**
- **Dongle Mode**
- **Dongle + SSD1306 OLED Display Mode**

## Case Modifications

The following case variations are planned:

- **Standard Case**
- **Logo-free Case**
- **Tilted Case**
- **Top-screwless Insert Assembly**

## Keymap

The default keymap is customized to fit my personal typing preferences.

You can easily modify the keymap using the tools described below.

## License & Credits

This repository contains hardware design files (3D-printable cases) and firmware configurations, each distributed under its respective license:

- **3D Case Files (`case/`):** Licensed under **CC BY-SA 4.0** (see `LICENSES/CC-BY-SA-4.0.txt`).
- **Firmware & Display Module (`config/`):** Licensed under the **MIT License** (see `LICENSES/MIT.txt`).

---

### Modifications & Attribution

#### 1. TOTEM Keyboard

- **Original Author:** GEIST (GEIGEIGEIST)
- **Source:** https://github.com/GEIGEIGEIST/TOTEM
- **License:** CERN Open Hardware Licence Version 2 - Permissive (CERN-OHL-P)
- **Copyright:** Copyright (c) 2022 GEIST
- **Modifications:** Modified the keyboard layout by removing the pinky-finger keys and updating the firmware configuration.
- **Notice:** The original license is included in `LICENSES/CERN-OHL-P-v2.txt`.

#### 2. TOTEM Redux Case

- **Author:** VOID
- **Source:** https://www.printables.com/model/840146-totem-redux
- **Original Design:** GEIGEIGEIST/TOTEM
- **License:** CC BY-SA 4.0 (subject to verification)
- **Modifications:** Further modified the case geometry for the TOTEM-PINKY_CRUSH layout, including additional case variations.

#### 3. ZMK Dongle Display

- **Author:** Maximilian Engl (englmaxi)
- **Source:** https://github.com/englmaxi/zmk-dongle-display
- **License:** MIT License
- **Copyright:** Copyright (c) 2024 Maximilian Engl
- **Usage:** Used as an external ZMK module through the West manifest.
