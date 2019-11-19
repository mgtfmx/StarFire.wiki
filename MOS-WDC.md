The MOS/WDC family of MCU includes:

* [6502](https://en.wikipedia.org/wiki/MOS_Technology_6502) - The MCU who sparked the home computer revolution. The [Atari 8-bit family computers](https://en.wikipedia.org/wiki/Atari_8-bit_family), [Commodore](https://en.wikipedia.org/wiki/Commodore_International) and Apple used this MPU, some special variations where used:
   - 6502C - The **“official”** 6502C was a version of the original 6502 able to run at up to 4 MHz. The **SALLY**, also referred to the 6502C, was a customized 6502 chip used in later Atari 8-bit computers. It has a HALT signal on pin 35 and a second R/W on pin 36 (these pin are not connected (N/C) on a standard 6502s). Pulling HALT low latches the clock, pausing the processor. This was used to sync the CPU with the video circuitry.
   - [6507](https://en.wikipedia.org/wiki/MOS_Technology_6507) - The 6507 was only widely used in two applications: the best-selling [Atari 2600](https://en.wikipedia.org/wiki/Atari_2600) video game console and Atari 8-bit family [peripherals](https://en.wikipedia.org/wiki/Atari_8-bit_computer_peripherals) including the 850 Serial & Parallel Interface, and floppy disk controllers for the 810 and 1050 disk drives.
   - [6510](https://en.wikipedia.org/wiki/MOS_Technology_6510) - A 6502 with a digital I/O port and a [tri-state](https://en.wikipedia.org/wiki/Tri-state_buffer) address bus, was the CPU utilized in the best-selling Commodore 64 and Commodore [1541](https://en.wikipedia.org/wiki/Commodore_1541).
   - [2A03](https://en.wikipedia.org/wiki/2A03) / [2A07](https://en.wikipedia.org/wiki/2A07) - 2A03 in NTSC consoles and 2A07 in PAL consoles (the difference being the [memory divider](https://en.wikipedia.org/wiki/Memory_divider) ratio and a lookup table for audio sample rates), this processor was produced by Ricoh exclusively for [Nintendo](https://en.wikipedia.org/wiki/Nintendo_Entertainment_System). It lacked the [binary-coded decimal](https://en.wikipedia.org/wiki/Binary-coded_decimal) mode but added 22 memory-mapped registers and on-die hardware for sound generation, joypad reading, and [sprite](https://en.wikipedia.org/wiki/Sprite_(computer_graphics)) list [DMA](https://en.wikipedia.org/wiki/Direct_memory_access).
   - [65C02](https://en.wikipedia.org/wiki/WDC_65C02) - The 65C02 is a CMOS version of the NMOS 6502 that was designed by Bill Mensch of the Western Design Center, featuring reduced power consumption, support for much higher clock speeds, new instructions, new addressing modes for some existing instructions, and correction of NMOS errata, such as the ``JMP ($xxFF)`` bug.
   - The MOS Technology **[6591](https://atariage.com/forums/topic/241219-a2600-clone-6591-chip-pinout/?tab=comments#comment-3291842)** and **[6592](https://hackaday.com/2012/04/07/the-teensiest-atari-2600-ever/)** are System on a chip that utilize a complete Atari 2600 in a 48-pin DIP package.
   - 65SC02 - The [Atari Lynx](https://en.wikipedia.org/wiki/Atari_Lynx) used a 4 MHz version of the chip, the 65SC02.
   - [HuC6280](https://en.wikipedia.org/wiki/Hudson_Soft_HuC6280) - The HuC6280 contains a 65C02 core which has several additional instructions and a few internal peripheral functions such as an [interrupt controller](https://en.wikipedia.org/wiki/Interrupt_controller), a [memory management unit](https://en.wikipedia.org/wiki/Memory_management_unit), a [timer](https://en.wikipedia.org/wiki/Timer), an 8-bit parallel I/O port, and a programmable sound generator ([PSG](https://en.wikipedia.org/wiki/Programmable_sound_generator)). The processor operates at two speeds, 1.79 MHz and 7.16 MHz.
* [65C816](https://en.wikipedia.org/wiki/65C816) - A 16-bit, static-core successor to the 65C02, the core of the [Apple IIGS](https://en.wikipedia.org/wiki/Apple_IIGS) computer and was the basis of the [Ricoh 5A22](https://en.wikipedia.org/wiki/Ricoh_5A22) processor that powered the popular Super Nintendo Entertainment System. 

* Spec sheets
* Schematics
* Development
   - [dasm](https://dasm-assembler.github.io/) ([github](https://github.com/dasm-assembler/dasm))
* Notable usages
   - Atari 2600, 5200, 7800, Lynx
   - Atari 400/800/XL/XE/XEGS
   - Apple IIc+/IIgs
   - Nintendo NES/SNES
   - Hudson **HuC6280** was a series of custom chip's for the PC-Engine/TurboGrafx-16, manufactured for Hudson by [Seiko Epson](https://en.wikipedia.org/wiki/Seiko_Epson) and [NEC](https://en.wikipedia.org/wiki/NEC) for the [PC-Engine/SuperGrafx](https://en.wikipedia.org/wiki/PC_Engine_SuperGrafx) and the most notable product using the HuC6280 is NEC's [TurboGrafx-16](https://en.wikipedia.org/wiki/TurboGrafx-16) video game console.
* External references
