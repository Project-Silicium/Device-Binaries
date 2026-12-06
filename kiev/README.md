## Firmware Info

- Device: Motorola Moto G 5G 
- Region: North America
- Version: `RZKS31.Q3-45-16-9-11` / `BOOT.XF.3.3-00316-BITRALAZ-1`

## Patches/Fixes

### ButtonsDxe:

- Reason: Helps navigating Menus (e.g. UEFI Menu)
- Patch: Key code was patched for the power button to be mapped as ENTER instead of SUSPEND.
- Patch Creator: [Gustave Monce](https://github.com/gus33000)

### DALSYSDxe:

- Reason: To avoid Mismatched Cached Copies.
- Patch:** Enabled Cache Coherence for UFS.
- Patch Creator: [Gustave Monce](https://github.com/gus33000)

### UsbMsdDxe:

- Reason: To make the Internal Storage be recognised as Hard Drives instead of USB Drives in Mass Storage.
- Patch: Changed Removable State to Non-Removable.
- Patch Creator: [N1kroks](https://github.com/N1kroks)

