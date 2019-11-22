# Commodore Business Machines (CBM)

* [Serial Port](https://www.c64-wiki.com/wiki/Serial_Port)
* [IEC Dissected](http://www.zimmers.net/anonftp/pub/cbm/programming/serial-bus.pdf)
* [How The VIC/64 Serial Bus Works by Jim Butterfield](https://groups.google.com/forum/#!msg/comp.sys.cbm/e4qxrtt5RP0/0q1EVUkV8moJ)
* [B128 FastBus](http://www.vintagecomputer.net/commodore/B128_FastBus/)
* [Commodore B Series Tips and Tricks](http://www.vintagecomputer.net/browse_thread.cfm?id=1)

***

# Storage

## [Serial-CBM](https://en.wikipedia.org/wiki/IEEE-488)

5¼"
* 1540
* [1541](https://en.wikipedia.org/wiki/Commodore_1541) - Entry Level Floppy Disk Drive.
* 1551
* [1570](https://en.wikipedia.org/wiki/Commodore_1570)
* [1571](https://en.wikipedia.org/wiki/Commodore_1571)/1572 - High-end 5¼" floppy disk drive. With its double-sided drive mechanism, it has the ability to use double-sided, double-density (DS/DD) floppy disks native. The 1572 is a dual drive version.
   - [6502](https://en.wikipedia.org/wiki/MOS_Technology_6502)@2MHZ
   - [6522](https://en.wikipedia.org/wiki/MOS_Technology_6522)/VIA **x2**
   - [6526](https://en.wikipedia.org/wiki/MOS_Technology_6526)/CIA
   - [WD1770](https://en.wikipedia.org/wiki/Western_Digital_FD1771)/WD1772
   - [GCR](https://en.wikipedia.org/wiki/Group_Coded_Recording)/[MFM](https://en.wikipedia.org/wiki/Modified_Frequency_Modulation)

3½"
* [1581](https://en.wikipedia.org/wiki/Commodore_1581) - A 3½-inch double-sided, double-density, floppy disk drive released in 1987. Stores 800 kilobytes using an [MFM](https://en.wikipedia.org/wiki/Modified_Frequency_Modulation) encoding but formats different from the MS-DOS (720 kB), Amiga (880 kB), and Mac Plus (800 kB) formats.
* [Pi1541](https://cbm-pi1541.firebaseapp.com/) - Pi1541 is a real-time, cycle exact, Commodore 1541 disk drive emulator that can run on a Raspberry Pi 3B, 3B+ or 3A+.

## [Parallel-CBM (IEEE-488)](https://en.wikipedia.org/wiki/IEEE-488)

8"
* 8060
* 8061
* 8062
* 8280

5¼"
* 2031
* 2040
* 3040
* 4031
* 4040
* 8050
* 8250
* SFD-1001

HD
* 9060/9090 a.k.a. D9060/[D9090](https://en.wikipedia.org/wiki/Commodore_D9060) - The only family of hard drives that Commodore made for both the home and business market - The electronics are identical in the D9090 and the D9060 unit; the only difference is the size of the installed hard drive, with a jumper set to distinguish between 4 or 6 disk heads. Originally intended for the metal-cased PET series of computers, they were also usable with the Commodore 64 and later models with an adapter.
  - 3 × ROM's (Two for CBM DOS communication with host computer, One for SASI communications for Hard Drive formatting- Track & Sector layout, 4 or 6 heads.)
  - 4 or 6 heads is selectable only by a hardware jumper located on the front of the DOS PCB.
  - 2 × MOS 6502 Microprocessors
  - 2 × 6532 RIOT I/O Chip
  - 1 × 6522 I/O chip
  - Disk system buffer = 4 kB (8 × 2114 SRAM chips) Commodore device number selectable between 8 - 11 (on IC 7H : 6532)
  - [CBM B 128 with D9090, Serial Bus, 8050 and 1571](https://www.youtube.com/watch?v=jBeFXDWbw8A)

***

# Commodore Semiconductor Group (CSG)

***

# Communities and Enthusiasts

* [New C64c Cases Available](http://c64os.com/post/newc64casesavailable)