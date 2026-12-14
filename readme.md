# TOTEM-PINKY_CRUSH

<img width="1019" height="372" alt="TOTEM_PINKY-CRUSH" src="https://github.com/user-attachments/assets/7fa080b6-6b81-447a-aad4-fea51a116045" />


TOTEM-PINKY_CRUSH is a modified version of [GEIGEIGEIST's TOTEM](https://github.com/GEIGEIGEIST/TOTEM), featuring a redesigned layout with the pinky-finger keys removed.

You can use either the original TOTEM PCB or a custom PCB that will be provided separately. Case files will also be added to the `case/` directory.

## Firmware

Three firmware configurations are available:

- **Default Mode**
- **Dongle Mode**
- **Dongle + SSD1306 OLED Display Mode**

- all firmware will includes dya studio.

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

- **TOTEM Keyboard:** GEIST ([GEIGEIGEIST/TOTEM](https://github.com/GEIGEIGEIST/TOTEM)) — CERN-OHL-P v2
  - Modified PCB for TOTEM V2 switch compatibility, hot-swap-only support, and pinky-key removal.
  - Modified the original ZMK firmware configuration.
- **TOTEM Redux Case:** VOID ([Printables](https://www.printables.com/model/840146-totem-redux)) — CC BY-SA 4.0
  - Removed the pinky-finger section and adapted the case design.
- **ZMK Dongle Display:** Maximilian Engl ([GitHub](https://github.com/englmaxi/zmk-dongle-display)) — MIT License
  - Used as an external ZMK module through the West manifest.
- **dya studio** cormaran ([cormoran/dya-studio](https://github.com/cormoran/dya-studio?tab=AGPL-3.0-1-ov-file)) — AGPL-3.0 License

See [`LICENSES/`](LICENSES/) for license texts and additional details.
