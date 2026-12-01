# Panasonic Lumix DMC-FS62 - Reverse Engineering & Modding Blueprint

- **Firmware**: `FS62_110.bin` (v1.10, 6489600 bytes)
- **MD5**: `e19812c4eee5a3bde98cbf80aaffeda1` (verified)
- **SHA-256**: `ff726dcc27eea5aadee5337b5c6d1798702e3904ecdd1f2f1b1f06398e74adbe`
- **SDRAM VMA**: `0x55be0000`
- **Ghidra 12.2 C**: **5,790 functions** (99.97% clean, 248,391 lines, 6.00 MB)

## Partitions (11)

| # | Name | File Offset | Size | Flash Address |
| :--- | :--- | :--- | :--- | :--- |
| `00` | `boot` | `0x600` | `0x4000` (16 KB) | `0x00000000` |
| `01` | `program` | `0x4600` | `0x2c0000` (2816 KB) | `0x00010000` |
| `02` | `storage` | `0x2c4600` | `0x0` (0 KB) | `0x00320000` |
| `03` | `eep_ow_a` | `0x2c4600` | `0x2000` (8 KB) | `0x00320000` |
| `04` | `eep_ow_b` | `0x2c6600` | `0x2000` (8 KB) | `0x00324000` |
| `05` | `eep_adj` | `0x2c8600` | `0x3000` (12 KB) | `0x00328000` |
| `06` | `eep_fix` | `0x2cb600` | `0x5000` (20 KB) | `0x0032b000` |
| `07` | `history` | `0x2d0600` | `0x10000` (64 KB) | `0x00330000` |
| `08` | `osdover` | `0x2e0600` | `0x180000` (1536 KB) | `0x00340000` |
| `09` | `osddata` | `0x460600` | `0x180000` (1536 KB) | `0x004c0000` |
| `10` | `frame_pack` | `0x5e0600` | `0x50000` (320 KB) | `0x00bd0000` |

## X-Ray Scan

```text
=== LUMIX FIRMWARE X-RAY: FS62 v1.10 ===
Partitions: 11
Program VMA (detected): 0x55be0000
Free Code Cave (0xFF) : 0x236014..0x2bffff (552.0 KB)
  DMC-          -> 0xff10:"DMC-FS62"
  .upd          -> 0x1e3d1d:"A:\\FS62e.upd", 0x1e3d29:"A:\\FS62.upd"
  .AHX          -> 0x1efab5:"U\\FS62.AHX", 0x1efac0:"\\FS62E.AHX"
  FIRMWARE.BIN  -> 0x207d45:"B:\\FIRMWARE.BIN", 0x207d55:"A:\\FIRMWARE.BIN"
  ROMDATA.BIN   -> 0x207d27:"B:\\ROMDATA.BIN", 0x207d36:"A:\\ROMDATA.BIN"
  SETUP.ADJ     -> 0x207b1b:"B:\\SETUP.ADJ", 0x207b29:"A:\\SETUP.ADJ", 0x207d0b:"UB:\\SETUP.ADJ"
  .RW2          -> 0x207e04:".RW2", 0x209143:".RW2"
  .RAW          -> 0x207dfe:".RAW", 0x209149:".RAW"
OSD Magic / Battery   : 0x12345678 / lockout @ 0x96248
```
