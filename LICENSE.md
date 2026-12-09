## License & Credits

This repository contains hardware design files, 3D-printable case models, and ZMK firmware configurations. Different components may be subject to different licenses.

### License Summary

- **3D Case Files (`case/`):** Derived from the TOTEM Redux remix by VOID, licensed under **CC BY-SA 4.0**. See `LICENSES/CC-BY-SA-4.0.txt`.
- **Original TOTEM Hardware Design:** Based on GEIGEIGEIST's TOTEM, distributed under **CERN-OHL-P v2** where applicable. See `LICENSES/CERN-OHL-P-v2.txt`.
- **ZMK Dongle Display:** An external dependency distributed under the **MIT License**. Its source code is not included in this repository.

---

### Modifications & Attribution

#### 1. TOTEM Keyboard

- **Original Author:** GEIST (GEIGEIGEIST)
- **Source:** https://github.com/GEIGEIGEIST/TOTEM
- **License:** CERN Open Hardware Licence Version 2 - Permissive (CERN-OHL-P)
- **Modifications:** Removed the pinky-finger keys and adapted the keyboard layout and related hardware design for TOTEM-PINKY_CRUSH.

#### 2. TOTEM Redux Case

- **Author:** VOID
- **Source:** https://www.printables.com/model/840146-totem-redux
- **Original Design:** GEIGEIGEIST/TOTEM
- **License:** CC BY-SA 4.0
- **Modifications:** Further modified the case geometry for the TOTEM-PINKY_CRUSH layout, including additional case variations.

#### 3. ZMK Dongle Display

- **Author:** Maximilian Engl (englmaxi)
- **Source:** https://github.com/englmaxi/zmk-dongle-display
- **License:** MIT License
- **Copyright:** Copyright (c) 2024 Maximilian Engl
- **Usage:** Used as an external ZMK module through the West manifest (`west.yml`). The module source code is maintained in its upstream repository and is not copied into this repository.
