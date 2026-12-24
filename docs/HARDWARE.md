# SingZau 1965 — hardware

The photographed board is an ESP32 VGA32 V1.4.

| Component | Connection |
|---|---|
| 7-inch VGA monitor | VGA cable; separate monitor power |
| PS/2 keyboard | KEYBOARD socket |
| PS/2 mouse | MOUSE socket |
| FAT32 microSD | Onboard slot |
| Powered speakers | 3.5 mm audio jack; separate speaker power |
| Board power | Rated 5 V micro-USB supply |

No soldering or additional GPIO wiring. Leave the expansion header and two-pin socket unused. The monitor, keyboard and mouse form the primary desktop interface. USB serial is intended for diagnostics and recovery, not everyday operation.

## Connection diagram

```text
VGA monitor ───── VGA     ┌──────────────┐
PS/2 keyboard ─── KEYBOARD│              │── microSD card
PS/2 mouse ────── MOUSE   │  VGA32 V1.4  │── 3.5 mm audio
                          │              │── 5 V micro-USB
                          └──────────────┘
```

## Internal GPIO reference

| Interface | GPIOs |
|---|---|
| VGA RGB222 | R21/22, G18/19, B4/5; HS23, VS15 |
| PS/2 keyboard | CLK33, DATA32 |
| PS/2 mouse | CLK26, DATA27 |
| microSD SPI | MOSI12, MISO2, SCLK14, CS13 |
| Audio | 25 |
| USB serial | TX1, RX3 |

Use the marked connectors, not GPIO jumpers. Switch off before plugging PS/2 devices or inserting the card.

Nominal 4 MB flash and 520 KB internal SRAM; confirm actual flash and external RAM at hardware bring-up. VGA, input, audio, storage and network operation remain to be physically qualified.
