## Firmware Infos

- **Device:** Redmi K80 Pro (`miro`), running POCO F7 Ultra firmware
- **Region:** EEA
- **Version:** `OS3.0.302.0.WOMEUXM`
- **Source:** Factory `uefi_a`, SHA256 `ad41a4e6c67ca6971c72e992787858ff903e3a176680ad3357c046b7f89479bd`

The original PE, DEPEX and RAW sections are preserved. Patched drivers are stored separately as `*.patched.efi`.

## Patches / Fixes

These apply the existing [annibale fixes](../annibale/README.md) to miro. The original ButtonsDxe, SPMIDxe, TzDxeLA, UFSDxe and UsbPwrCtrlDxe binaries are byte-identical to annibale. PmicDxe and QcomChargerDxeLA fixes are relocated to the corresponding instruction sequences in the miro firmware.

### ButtonsDxe

- **Reason:** Make the power button usable in UEFI.
- **Patch:** Change the Qualcomm key code `0x102` to Enter (`0xD`).
- **Patch Creator:** [Gustave Monce](https://github.com/gus33000)

### PmicDxe

Must be paired with the SPMIDxe patch.

- **Reason:** Avoid a crash during UEFI initialization.
- **Patch:** Skip minimal PMIC initialization, two PMIC initialization calls and the PMIC peripheral disable call.
- **Patch Creators:** [Kancy Joe](https://github.com/sunflower2333), [Robotix22](https://github.com/Robotix22)

### QcomChargerDxe

- **Reason:** Avoid a crash during UEFI initialization.
- **Patch:** Skip the same protocol calls and initialization function as annibale.
- **Patch Creator:** [Robotix22](https://github.com/Robotix22)

### SPMIDxe

Must be paired with the PmicDxe patch.

- **Reason:** Avoid a crash during UEFI initialization.
- **Patch:** Skip SPMI PIC initialization.
- **Patch Creator:** [Kancy Joe](https://github.com/sunflower2333)

### TzDxeLA

- **Reason:** Avoid a crash during UEFI initialization.
- **Patch:** Set the global TZ applet variable to `TRUE`.
- **Patch Creator:** [N1kroks](https://github.com/N1kroks/)

### UFSDxe

- **Reason:** Allow UFS access after the Android bootloader hands over control.
- **Patch:** Replace the UFS sleep call with the UFS wakeup call and add UFS link wakeup.
- **Patch Creators:** [Kancy Joe](https://github.com/sunflower2333), [N1kroks](https://github.com/N1kroks/)

### UsbPwrCtrlDxe

- **Reason:** Avoid a crash when starting USB device mode.
- **Patch:** Use fixed SDP (`6`) for port 0 charger detection instead of PMIC (`2`).
- **Patch Creator:** [wljf817](https://github.com/wljf817/)
