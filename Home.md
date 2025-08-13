# MiSTle - FPGA Retro Computing Framework

![MiSTle](.assets/mist_mistle.png)

MiSTle is a successor of the [MiST project](https://github.com/mist-devel).

Like MiST, the MiSTle project aims to make FPGA based retro computing simple and affordable. Unlike MiST, MiSTle tries to be hardware-agnostic. MiST came with one dedicated hardware, and most clones were just rebrandings of the very same hardware. MiSTle instead aims to be a framework allowing to choose between different FPGA's and MCU's to build from.

## A typical MiSTle setup
![Typical setup](.assets/mistle_main_photo.jpeg)

A MiSTle setup usually consists of an FPGA and an MCU. The FPGA runs the retro
core itself based a hardware description of the retro machine. Various
cores have been implemented for the MiSTle like e.g.:

  - [MiSTeryNano](https://github.com/MiSTle-Dev/MiSTeryNano), Atari ST
  - [NanoMig](https://github.com/MiSTle-Dev/NanoMIG), Commodore Amiga
  - [NanoMac](https://github.com/MiSTle-Dev/NanoMac), Apple Macintosh Plus
  - [C64 Nano](https://github.com/MiSTle-Dev/C64Nano), Commodore C64
  - [VIC20 Nano](https://github.com/MiSTle-Dev/VIC20Nano), Commodore VIC20
  - [A2600 Nano](https://github.com/MiSTle-Dev/A2600Nano), Atari VCS 2600
  - [NanoApple2](https://github.com/MiSTle-Dev/NanoApple2), Apple IIe

The MCU runs the [FPGA-Companion
firmware](https://github.com/MiSTle-Dev/FPGA-Companion) and provides
support functions for the overall system control through the
on-screen-display and assists with modern peripherals like the SD card
or USB peripherals.
