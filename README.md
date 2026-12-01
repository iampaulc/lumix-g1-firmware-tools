# Panasonic Lumix DMC-G1 - Full Firmware Reverse Engineering, Decompilation & Modding Toolkit

Complete reverse engineering and full **Ghidra MN103S C decompilation (3,398 functions / 124,528 lines of C)** for the **Panasonic Lumix DMC-G1** (v1.50, MN103S / AM33, uITRON RTOS), powered by our universal **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** (`lumix_fw_tool.mjs`).

## Highlights

- **Firmware Format (Raw Plaintext M4/3)**:
  - Container format: **Raw plaintext MN103S firmware image** (no `UPD\0` encryption wrapper — direct flash image).
  - MD5: `6678ffaff7b458dfb6a4558eec3e9450`.
  - SHA-256: `c216f32811dc78343e953e9946ce3abcd91f99c539a48f400d14aec3528e483b`.
- **Full C Decompilation Included (`decompiled/g1_program_all.c`)**:
  - `G1___150_DECRYPTED.bin` mapped at exact SDRAM execution base **`0x40000000`** (`mn10300:LE:32:default`).
  - **3,398 functions** decompiled (**99.85% clean**, **124,528 lines of C**, ~2.84 MB) + searchable index (`decompiled/functions_index.txt`).

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| `lumix_fw_tool.mjs` | Universal zero-dependency CLI ([open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)) |
| `decompiled/g1_program_all.c` | Full Ghidra 12.2 C decompilation of `G1___150_DECRYPTED.bin` (`@0x40000000`) |
| `decompiled/functions_index.txt` | Address, size, and name index of all discovered functions |
| `G1___150.bin` | Official v1.50 firmware image |
| `G1_MODDING_BLUEPRINT.md` | Memory map, SDRAM base & modding targets |
| `HANDOFF.md` | Quick-start guide to resume modding on any PC |
| `ghidra_scripts/ExportAllC.java` | Headless Ghidra 12.x C export script |

---

## Quick Usage

```bash
node lumix_fw_tool.mjs wrap-elf G1___150.bin g1_program.elf auto
```
