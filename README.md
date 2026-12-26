# SingZau 1965

<!-- hbu-portfolio-badges -->
[![License](https://img.shields.io/github/license/James-HoneyBadger/SingZau_1965)](https://github.com/James-HoneyBadger/SingZau_1965/blob/main/LICENSE)
<!-- /hbu-portfolio-badges -->

[Project Wiki](https://github.com/James-HoneyBadger/SingZau_1965/wiki)

**A little modern computer. Built for the pleasure of computing.**

*Simplicity is the ultimate sophistication.*

SingZau 1965 is a standalone ESP32-based personal hobby computer by James Temple, running its own native C operating system. Its design is graphical-first: the desktop, rather than a command prompt, is the normal way to operate the computer.

## Hardware

One ESP32 VGA32 V1.4, a 7-inch VGA monitor, PS/2 keyboard and mouse, FAT32 microSD card, powered speakers and a 5 V micro-USB supply.

**No soldering, breadboard or extra GPIO wiring.**

[Hardware and connections](docs/HARDWARE.md)

## SingZau/OS

The intended experience is a contemporary light graphical desktop with a mouse-driven launcher, menus, and keyboard navigation. Everyday tasks such as managing files, editing text, drawing, changing settings and starting applications should be accessible from the desktop without requiring shell commands. Applications return to the desktop when closed.

The retro terminal is an optional application for command-line work; SingZau BASIC and the native C SDK support programming on and for the system. HB RetroLink is planned for local resource sharing with other systems, including Vega/OS. SingZau remains its own independent operating system.

### Planned applications

- **HBU:** HB PILOT, TesseraGrid, HB Olbers, LoreSmith Player, Pebble Pal, HB Organizer.
- **Utilities:** File Manager, Text Editor, Calculator, Paint, Terminal, Clock, Image Viewer, Settings, System Monitor, Diagnostics, Help, System Backup.
- **Games:** Solitaire, Minesweeper, Snake, Reversi, Connect Four, Chess, Breakout, Sudoku.

## Status

In development. The initial host tests and ESP32 build have passed. Native applications, drivers, BASIC, SDK, RetroLink and a desktop emulator are in development; physical qualification is pending.

Personally maintained by James Temple. Existing copyright and license notices remain in effect.

Original project source is distributed under [GPLv3](LICENSE), subject to existing third-party and component-specific terms.

## Community

Join the [Honey Badger Universe Discord](https://discord.gg/Vu2sq8WYbN) for informal project discussion. Please use GitHub for reproducible bug reports and source changes.
