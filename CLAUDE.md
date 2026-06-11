# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Repository Is

This is a collection of ready-to-use Clover EFI bootloader folders for installing macOS (Hackintosh) on Mechrevo laptops. It contains no application source code, no build system, and no tests — it is configuration data (plists), compiled ACPI tables, kernel extensions (kexts), and EFI driver binaries.

**Critical constraint:** every top-level folder targets one specific laptop model/hardware variant. Files must never be copied or "synced" between model folders — the README explicitly warns that using another model's files can break a user's machine. A kext or SSDT that looks identical by name may differ in version or patched content between models. Treat each model folder as an independent unit.

## Repository Structure

Each top-level directory is one laptop model (e.g. `Mechrevo Z2 AIR/`, `Mechrevo S1 MX150 Version/`, `Mechrevo Z2 X8TI X8TI PLUS GTX Version/`). Each contains a standard Clover EFI tree:

```
<Model>/EFI/
├── BOOT/BOOTX64.efi              # UEFI boot entry point
└── CLOVER/
    ├── config.plist              # Main Clover config (XML plist, text-editable)
    ├── ACPI/patched/*.aml        # Compiled SSDT patches (battery, backlight, dGPU disable, USB, XOSI...)
    ├── kexts/Other/              # Kernel extensions injected for all macOS versions
    ├── drivers64UEFI/*.efi       # UEFI drivers (AptioMemoryFix, ApfsDriverLoader, etc.)
    ├── OEM/SystemProductName/    # Per-board config-sample.plist overrides
    ├── themes/                   # Clover GUI themes
    ├── doc/                      # Upstream Clover documentation
    └── tools/                    # EFI shell tools
```

One exception: `Mechrevo X6TI-S 7700HQ/` uses a Chinese-named layout `EFI合集/` ("EFI collection") with two complete EFI trees: `安装/` (for installation) and `使用/` (for daily use after install).

## Key Conventions

- **`config.plist` is XML** and safely editable as text. Validate after editing, e.g. `python3 -c "import plistlib,sys; plistlib.load(open(sys.argv[1],'rb'))" "<path>/config.plist"`. SMBIOS values (e.g. `MacBookPro15,1` for the 8750H models) are deliberate per-model choices — do not change them casually.
- **`.aml` files are compiled ACPI tables**; the `.dsl` sources are not in the repo. Modifying them requires decompiling/recompiling with `iasl` — do not hand-edit the binaries.
- **Kexts live in `kexts/Other/`** (version-independent injection). Kext sets differ by hardware era:
  - Older models (X6, X7TI, X6TI-S): FakeSMC + sensor plugins, IntelGraphicsFixup/NvidiaGraphicsFixup/Shiki (legacy Lilu plugins later merged into WhateverGreen), ApplePS2SmartTouchPad.
  - Newer models (Z2/Z2 AIR/X8TI/S1/X2): Lilu + WhateverGreen, CPUFriend + CPUFriendDataProvider, VoodooI2C, VoodooPS2Controller, USBPorts.
  - Do not "modernize" or unify kext sets across models unless explicitly asked; version pinning is often intentional for the target macOS release.
- **`README.md` doubles as the changelog**: dated update notes (`#YYYY.MM.DD`) are prepended at the top, above the supported-models list. Follow that format when documenting changes.
- Some folder and file names contain spaces and Chinese characters — always quote paths in shell commands.

## What You Cannot Do Here

There is no way to build, lint, or boot-test these EFI folders in this environment. Verification is limited to plist syntax validation and structural consistency checks. Flag any functional change (kext swap, ACPI patch, config edit) as untested and requiring validation on real hardware.
