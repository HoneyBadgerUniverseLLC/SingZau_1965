# SingZau 1965

**A breadboard computer for the modern retro-computing enthusiast.**

A hobby computing project by **Honey Badger Universe LLC**.

## Introduction

SingZau 1965 is an experimental personal computer that combines the simplicity and spirit of early computing with modern microcontroller technology.

Built around the Raspberry Pi Pico 2, the computer is intended to provide a self-contained computing environment featuring VGA graphics, keyboard and mouse input, removable storage, its own operating system, programming tools, utilities and games.

The project embraces hands-on electronics, systems programming and the enjoyment of building a computer from individual components.

## Project Status

**Planning and design stage — December 2026.**

The hardware architecture, operating system feature set and initial application collection have been agreed upon. Implementation and hardware qualification remain pending.

## Hardware

| Component | Planned specification |
|---|---|
| Processor board | Raspberry Pi Pico 2 |
| Microcontroller | RP2350 |
| Graphics interface | Digilent Pmod VGA 410-345 |
| Display | Standard VGA monitor |
| Target resolution | 640 × 480 |
| Target color depth | 12-bit RGB444 |
| Keyboard | USB via OTG |
| Mouse | USB via OTG |
| Storage | SPI microSD card |
| Logic voltage | 3.3 V |
| Construction | Solderless breadboard |
| Expansion | Available GPIO interfaces |

The initial computer will be assembled using existing components, without requiring a custom printed circuit board or enclosure.

Audio and Ethernet are potential optional expansions.

## SingZau/OS

SingZau/OS is the planned native operating system for SingZau 1965, written in C and designed specifically for its embedded hardware.

Planned features include:

- Graphical desktop environment
- Application launcher
- Keyboard and mouse navigation
- Retro command-line terminal
- Removable storage and file management
- Configurable visual themes
- Selectable startup modes
- System monitoring and diagnostics
- Startup self-test
- Safe boot and recovery
- System backup
- Integrated programming environment
- Native application development support

SingZau/OS is intended to operate as a standalone computing environment rather than requiring a connected host computer for everyday use.

## Retro Terminal Mode

Alongside its graphical desktop, SingZau/OS will feature a traditional, keyboard-driven terminal environment inspired by classic computer systems.

The terminal will provide access to operating system commands, files, applications, system information and programming tools.

Users will be able to experience SingZau 1965 as either a graphical personal computer or a traditional command-line system.

## Built-in Applications

The initial application collection comprises 26 planned applications.

### Honey Badger Universe Applications

| Application | Purpose |
|---|---|
| HB PILOT | Educational programming language |
| TesseraGrid | Cellular automata simulation |
| HB Olbers | CHIP-8 emulation |
| LoreSmith Player | Interactive fiction |
| Pebble Pal | Virtual companion |
| HB Organizer | Personal organization |

### System Utilities

| Application | Purpose |
|---|---|
| File Manager | Browse and manage files |
| Text Editor | Edit text and source files |
| Calculator | Everyday calculations |
| Paint | Create simple graphical artwork |
| Terminal | Command-line access |
| Clock | Time display |
| Image Viewer | View supported image files |
| Settings | Configure the operating system |
| System Monitor | Monitor system resources |
| Diagnostics | Examine hardware and system operation |
| Help | Built-in documentation |
| System Backup | Backup system files and settings |

### Games

- Solitaire
- Minesweeper
- Snake
- Reversi
- Connect Four
- Chess
- Breakout
- Sudoku

All 26 applications are planned for native integration and will be tested before the first hardware-qualified release.

## SingZau BASIC

SingZau 1965 will include its own BASIC interpreter, implemented natively in C.

Designed for experimentation, education and recreational programming, SingZau BASIC will provide:

- Interactive programming prompt
- Numeric and string variables
- Arithmetic expressions
- Conditional execution and loops
- Subroutines
- Graphics commands
- File operations
- Program loading and saving on microSD
- Example programs
- Language reference documentation

SingZau BASIC will allow users to write and run programs directly on the computer, in the tradition of classic personal computers.

## Native Application SDK

A dedicated software development kit will enable developers to create their own native C applications for SingZau/OS.

The planned SDK will include:

- Application development tools
- Documented operating system APIs
- Application templates
- Example source code
- Graphics and input interfaces
- File and storage interfaces
- Application installation and removal using microSD storage
- Developer documentation

The objective is to make SingZau 1965 an extensible computing platform rather than a closed collection of built-in applications.

## Development Roadmap

- [x] Establish project identity and scope
- [x] Select initial hardware architecture
- [x] Define operating system features
- [x] Select 26 bundled applications
- [x] Plan BASIC interpreter and native SDK
- [ ] Implement firmware and hardware interfaces
- [ ] Develop SingZau/OS
- [ ] Implement graphical desktop and retro terminal
- [ ] Integrate and test all 26 applications
- [ ] Develop SingZau BASIC
- [ ] Develop native application SDK
- [ ] Complete host-based software qualification
- [ ] Assemble and test physical breadboard computer
- [ ] Publish build instructions and documentation
- [ ] Release the first hardware-qualified version

## Philosophy

SingZau 1965 is a hobby project built for the pleasure of exploring computer architecture, electronics and operating system development.

It celebrates an era when computers were machines to be understood, experimented with and programmed.

Modern silicon. Classic computing spirit.

## License

Software licensing will be established before the first source-code release.

---

**SingZau 1965 · SingZau/OS**

A Honey Badger Universe LLC project.
