# Panasonic Lumix DMC-G1 - Reverse Engineering & Modding Blueprint

- **Firmware**: `G1___150.bin` (v1.50, 8912930 bytes)
- **MD5**: `6678ffaff7b458dfb6a4558eec3e9450` (verified)
- **SHA-256**: `c216f32811dc78343e953e9946ce3abcd91f99c539a48f400d14aec3528e483b`
- **SDRAM VMA**: `0x40000000`
- **Ghidra 12.2 C**: **3,398 functions** (99.85% clean, 124,528 lines, 2.84 MB)

## Partitions (1)

| # | Name | File Offset | Size | Flash Address |
| :--- | :--- | :--- | :--- | :--- |
| `00` | `raw_firmware` | `0x0` | `0x880022` (8704 KB) | `0x40000000` |

## X-Ray Scan

```text
Raw plaintext MN103S firmware image (no UPD container wrapper).
```
