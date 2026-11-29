# Memory Management and Mapping

## Overview

- The mainboard is shipped with 256KB of Static RAM, which can be expanded by
  the user.
- At boot the entire ROM is overlaid at address `0x00'0000`.

## Main Memory Map

|     Address Range     |   Size   | Description                        |
| :-------------------: | :------: | :--------------------------------- |
| `0x00'0000-0x03'ffff` | `256KB ` | SYSRAM (System RAM)                |
| `0x04'0000-0x05'ffff` | `128KB ` | Reserved (Future SYSRAM expansion) |
| `0x06'0000-0x07'ffff` | `128KB ` | Reserved (Future SYSRAM expansion) |
| `0x08'0000-0x09'ffff` | `128KB ` | Reserved (Future SYSRAM expansion) |
| `0x0a'0000-0x0a'ffff` | `64KB  ` | MMIO                               |
| `0x0b'0000-0x0b'ffff` | `64KB  ` | MMIO (Mirror)                      |
| `0x0c'0000-0x0f'ffff` | `256KB ` | SYSROM (System ROM)                |
| `0x10'0000-0x3f'ffff` | `3MB   ` | Reserved                           |
| `0x40'0000-0x7f'ffff` | `4MB   ` | EXRAM (Expansion RAM)              |
| `0x80'0000-0xff'ffff` | `8MB   ` | Expansion Address Space            |

> When `/AS` is asserted, a watchdog is begins counting until `/DTACK` or
> `/BERR` is asserted. The watchdog is made out a 8-bit counter, counting 64
> cycles.
> 1. CPU asserts `/AS`.
> 2. Watchdog begins counting.
> 3. Peripheral responds with `/DTACK` or another device asserts `/BERR`.
> 4. Counter stops and resets.
> 5. If timeout threshold is reached, time out circuits asserts `/BERR`.
> 6. `/BERR` remains asserted until the current bus transaction terminates.

> Memory Map is subject to changes.


### System RAM Layout

|     Address Range     |  Size   | Description             |
| :-------------------: | :-----: | :---------------------- |
| `0x00'0000-0x00'03ff` | `1KB  ` | Exception Vector Table  |
| `0x00'0400-0x00'0fff` | `3KB  ` | BIOS Memory / Boot Info |
| `0x00'1000-0x00'ffff` | `60KB ` | Kernel Heap             |
| `0x01'0000-0x03'ffff` | `192KB` | User Heap               |

### MMIO Memory Map

|     Address Range     |   Size   | Description      |
| :-------------------: | :------: | :--------------- |
| `0x0a'0000-0x0a'00ff` | `256B  ` | VDP Registers    |
| `0x0a'0100-0x0a'01ff` | `256B  ` | System Control   |
| `0x0a'0200-0x0a'7fff` | `31.5KB` | (Unassigned)     |
| `0x0a'8000-0x0a'8fff` | `4KB   ` | Expansion Slot 0 |
| `0x0a'9000-0x0a'9fff` | `4KB   ` | Expansion Slot 1 |
| `0x0a'a000-0x0a'afff` | `4KB   ` | Expansion Slot 2 |
| `0x0a'b000-0x0a'bfff` | `4KB   ` | Expansion Slot 3 |
| `0x0a'c000-0x0a'ffff` | `16KB  ` | (Unassigned)     |

> Unassigned regions assert /DTACK on access. Write does nothing and reads can
> return garbage data.

#### MMIO - VDP Registers

- [Video Display Processor](docs/vdp.md)

#### MMIO - System Control

> SYS_MMIO: 0x0a'0100

```asm
;=====================
; System and Firmware
;=====================
SYS_MMIO + 0x00 -> SYS_FLAGS | RW
  F  E  D  C  B  A  9  8  7  6  5  4  3  2  1  0
  .  .  .  .  .  .  .  .  .  .  .  .  .  .  .  O

  [0:0] O - OVERLAY -> When clear, overlay ROM on the first 256KB of SYSRAM
```

---

> rbt-docs © 2026 by aCube is licensed under CC BY-SA 4.0.<br>
> See https://creativecommons.org/licenses/by-sa/4.0/
