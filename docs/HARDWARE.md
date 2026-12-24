# SingZau 1965 — breadboard wiring, USB edition
December 24, 2026 • Approved Freenove hardware baseline; **wiring reference not yet physically qualified**.

The primary build is the minimal, single-processor USB configuration. Earlier three-processor/dual-SD hardware is optional expansion. Other hardware platforms are optional and not required.

Reference: Freenove ESP32/ESP32-S3 Breakout Board V1.2 with a compatible Freenove ESP32-S3 development board (prefer PSRAM). The currently installed classic ESP32 is a spare. Verify the exact S3 board revision and native USB power path. Some Freenove S3 revisions document a GPIO19 ADC conflict, which must be resolved before USB host use. The VGA32 remains separate for Vega.

Use the ESP32S3 silkscreen column. With antenna at top and DC jack at bottom, L01–L20 and R01–R20 denote left/right screw-terminal positions counted top to bottom (our numbering, not manufacturer labels). See the [wiring diagram](freenove-wiring.svg).

![Freenove screw-terminal and breadboard wiring reference](freenove-wiring.svg)

## Functional wiring diagram

```text
                 7-inch VGA LCD
                (own power supply)
                       ^
                       | VGA cable
                 Digilent Pmod VGA
                 J1 + J2 (3.3 V)
                       ^
                   14 GPIOs
                       |
  rated supply --> ESP32-S3 ----- USB OTG host port
  Freenove breakout     |           | 5 V VBUS via verified host power path
                        |           v
              3.3 V logic       3-port USB hub
               six GPIOs        |       |       |
                        |     Keyboard Mouse  Thumb drive
                74AHCT245 buffer
                        |
               1602A character LCD
                  5 V + contrast

    Common low-voltage signal GND for board, VGA and LCD.
    No tied-together independent positive power outputs.
```

## 1. Pmod VGA (Digilent 410-345, Rev C pinout reference)

Identify J1, J2 and pin 1 from the actual PCB markings and manual. The diagram on the packaging is not a substitute for the actual signal tables. Power both headers from a verified 3.3 V supply, never 5 V. Route short aligned signal wires and ground returns. Keep the monitor separately powered.

| Header | Pin | Signal | ESP32-S3 connection |
|---|---:|---|---|
| J1 | 1 | R0 | L03 / GPIO4 |
| J1 | 2 | R1 | L04 / GPIO5 |
| J1 | 3 | R2 | L05 / GPIO6 |
| J1 | 4 | R3 | L06 / GPIO7 |
| J1 | 5 | GND | R20 / GND |
| J1 | 6 | VCC | L01 / 3.3 V |
| J1 | 7 | B0 | L17 / GPIO12 |
| J1 | 8 | B1 | L18 / GPIO13 |
| J1 | 9 | B2 | L19 / GPIO14 |
| J1 | 10 | B3 | L07 / GPIO15 |
| J1 | 11 | GND | R20 / GND |
| J1 | 12 | VCC | L01 / 3.3 V |
| J2 | 1 | G0 | L11 / GPIO8 |
| J2 | 2 | G1 | L14 / GPIO9 |
| J2 | 3 | G2 | L15 / GPIO10 |
| J2 | 4 | G3 | L16 / GPIO11 |
| J2 | 5 | GND | R20 / GND |
| J2 | 6 | VCC | L01 / 3.3 V |
| J2 | 7 | HS | L08 / GPIO16 |
| J2 | 8 | VS | L09 / GPIO17 |
| J2 | 9,10 | NC | Leave unconnected |
| J2 | 11 | GND | R20 / GND |
| J2 | 12 | VCC | L01 / 3.3 V |

GPIO numbers are the silkscreen labels, NOT header position numbers. VGA timing is a firmware feasibility gate: investigate ESP32-S3 LCD/RGB/DMA peripheral or another validated hardware-timed method; do not attempt software bit-banging at VGA pixel rate. Target 640 × 480 timing first, with reduced logical rendering resolution or color depth as needed. GPIO41/42 are assigned to the diagnostic LCD; no VGA pixel clock wire is required by this Pmod. Do not assume advertised LCD peripheral speed guarantees valid VGA video.

## 2. Bare 1602A LCD (four-bit, write-only)

The pictured module has a conventional 16-pin header. Confirm controller, pin markings, 5 V operation and LED resistor before power. Use a breadboard-friendly 74AHCT245 (DIP-20) to buffer the six 3.3 V outputs to 5 V logic, fixed A-to-B; do not allow LCD reads or 5 V signals into ESP32 GPIO. An appropriate I2C backpack with level translation is an alternative, not required.

| LCD pin | Name | Connection |
|---:|---|---|
| 1 | VSS | GND |
| 2 | VDD | Verified 5 V rail |
| 3 | VO | Wiper of 10 kΩ contrast potentiometer; ends to 5 V/GND |
| 4 | RS | Buffer B1 (pin 18), input A1 (pin 2) from R03 / GPIO1 |
| 5 | RW | GND (write only) |
| 6 | E | Buffer B2 (pin 17), input A2 (pin 3) from R04 / GPIO2 |
| 7–10 | D0–D3 | Leave unconnected in four-bit mode |
| 11 | D4 | Buffer B3 (pin 16), input A3 (pin 4) from L10 / GPIO18 |
| 12 | D5 | Buffer B4 (pin 15), input A4 (pin 5) from R17 / GPIO21 |
| 13 | D6 | Buffer B5 (pin 14), input A5 (pin 6) from R06 / GPIO41 |
| 14 | D7 | Buffer B6 (pin 13), input A6 (pin 7) from R05 / GPIO42 |
| 15 | A | Backlight positive, via verified current-limiting circuit |
| 16 | K | GND (confirm module backlight polarity) |

Buffer wiring: pin 20 to 5 V; pin 10 GND; DIR pin 1 high (5 V, selects A-to-B); /OE pin 19 low (GND); unused A7/A8 pins 8/9 to GND, B7/B8 pins 12/11 unconnected. Fit 100 nF ceramic decoupling close to VCC/GND. Use pull-downs (e.g. 10 kΩ) on used A inputs so LCD inputs remain defined during processor reset. Verify both rails rise together or provide suitable isolation if powering independently. Start with backlight disconnected; fit the correct current-limiting resistor if not present onboard and verify current against module specifications. Never feed 5 V back into the ESP32.

### Exact breadboard positions

Orient a standard breadboard with A–E above the center gap and F–J below it, row numbers increasing left to right. Insert the DIP-20 buffer across the gap with its notch facing left, **pin 1 at F8, pin 20 at E8**.

| Signal | Freenove terminal | Buffer input hole | Buffer output hole | LCD pin |
|---|---|---|---|---|
| RS | R03 / GPIO1 | H9 | B10 | 4 |
| E | R04 / GPIO2 | H10 | B11 | 6 |
| D4 | L10 / GPIO18 | H11 | B12 | 11 |
| D5 | R17 / GPIO21 | H12 | B13 | 12 |
| D6 | R06 / GPIO41 | H13 | B14 | 13 |
| D7 | R05 / GPIO42 | H14 | B15 | 14 |

H8 and B8 to verified 5 V; B9 and H15–H17 to ground; B16/B17 unconnected. Fit 100 nF between D8 and D9 (VCC and grounded /OE row), and six 10 kΩ pull-downs from I9–I14 to ground. Pot ends B21 (5 V) and B23 (GND); wiper B22 to LCD pin 3. Connect L20 only as a verified 5 V source and R20 to common ground. Backlight initially disconnected.

## 3. USB host and power

Use the native USB OTG connector, not the USB-to-UART programming connector. GPIO19 (D−) and GPIO20 (D+) are reserved exclusively for USB; leave R19/R18 unwired on the breakout and breadboard. Use a proper data-rated host cable/adapter and the mini hub. Do not route USB high-speed data lines across a breadboard. The host board must provide a suitable current-limited, regulated 5 V VBUS (or use a properly powered hub with compliant upstream behavior). Check the board schematic, connector roles, current budget, and host power switching; the exact Freenove S3 revision must support native USB host operation without GPIO19 conflicts and with a verified VBUS path. Do not improvise USB VBUS injection or join USB power sources.

The three hub outputs go to USB HID keyboard, HID mouse and USB mass-storage thumb drive. Use ESP-IDF's USB host stack with external hub support and both HID/MSC drivers; qualify all three active together including endpoint/channel limits and hub compatibility (especially low-speed HID through hub). Separate serial maintenance via the board's USB-UART interface or verified 3.3 V TTL adapter; avoid backfeeding. Format only a designated test drive FAT32, with backup of existing data first.

## 4. Breadboard rails and parts

- One Freenove V1.2 breakout with compatible ESP32-S3 board; one small breadboard for the LCD support circuit; short jumpers.
- Pmod VGA, VGA cable, 7-inch monitor with rated independent power.
- 1602A LCD, 74AHCT245, 100 nF bypass capacitor, 10 kΩ contrast pot, input pull-downs and backlight resistor if required.
- Mini USB hub, USB keyboard, mouse and one thumb drive.
- Rated board supply and suitable host power arrangement. The breakout barrel jack is marked 7–12 V; verify polarity and capacity. Use a 5 V USB adapter only on a compatible USB power path, not the barrel jack. The photographed APD5-2 adapter is labelled 5 V/2.4 A; use only after verifying certification/output/load capability. HW-131 is optional, not assumed sufficient for powering a USB hub.
- Common low-voltage ground; label 3.3 V and 5 V rails. Verify breadboard split rails and polarity with meter. Do not use 5 V on Pmod VGA or GPIO. Keep GPIO0,3,45,46 strapping pins, GPIO35–37 on reserved octal-memory models, and board LED pins free of external loads; GPIO43/44 reserved for UART.
- Board-specific USB VBUS provision and compatibility remain pending exact S3 revision and physical verification.

## 5. Bring-up and qualification

1. Build and run host-side software tests; check pin map against actual board and required VGA/USB driver resources.
2. With all power disconnected, check rails, continuity, orientation and shorts. Power the board alone; verify 3.3 V and 5 V where specified.
3. Bring up the 1602A first, confirm stable boot messages.
4. Connect VGA and independently powered monitor; test sync, color bars and terminal; assess signal integrity and memory.
5. Verify USB host power separately, then enumerate keyboard, mouse and test thumb drive one at a time, then simultaneously; test unplug/reconnect and storage flush.
6. Run all 26 applications, BASIC, SDK and repeat cold boots; physical qualification remains separate from host simulations.

References:
- Digilent Pmod VGA reference manual: https://digilent.com/reference/_media/reference/pmod/pmodvga/pmodvga_rm.pdf
- Freenove ESP32/ESP32-S3 Breakout Board V1.2: use board markings and the manufacturer documentation for the exact compatible processor board.
- Espressif USB host API: https://docs.espressif.com/projects/arduino-esp32/en/latest/libraries/usb_host.html
- Espressif ESP32-S3 USB hub configuration: https://docs.espressif.com/projects/esp-idf/en/v5.4/esp32s3/api-reference/kconfig.html
- TI SN74AHCT245: https://www.ti.com/product/SN74AHCT245
