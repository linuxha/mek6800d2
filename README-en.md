# Motorola MEK6800D2

**Note:** This is a copy of [Constantino Palacio mek6800d2 repos](https://github.com/Constantino-Palacio/mek6800d2). I'm translating it into English and adding additional material related to the MEK6800D2.

<div align="center"><img src="./images/Motorola_MEK6800D2.jpg" style="width:75%;height:75%;text-align:center;"></img></div>

The Motorola MEK6800D2 kit is an SBC (Single-Board Computer) based on the MC6800 processor, manufactured by Motorola around 1977. It consists of a main circuit board containing the system components, and a secondary board featuring a matrix keypad, a hexadecimal display, and control logic for a cassette drive used to store data and programs. It is an improved version of the [MEK6800D1](https://www.sardis-technologies.com/pre-st29/mekd1.htm), which could only be connected to an EXORciser bus and controlled via a serial terminal.

The kit used here does not include the keypad board; therefore, an equivalent module—based on the original Motorola design but simplified to reduce circuit size and component costs—was [constructed](./display.md). It should be noted that the keypad module is essential for the kit's operation, as no tasks can be performed without it (unless extensive modifications are made to the circuit). ## General Description

The main module includes:
- Motorola MC6800 MPU
- 1 KB of ROM containing the JBUG monitor program
- 256 bytes of RAM
- 2 MC6820 I/O modules
- 1 MC6850 serial communication module
- Logic for the EXORciser interface

The following image shows the components of the MPU module:
<div align="center"><img src="./images/esp-cpu-board.jpg" style="width:75%;height:75%;text-align:center;"></img></div>

The original keypad module contains:
- 16 keys for hexadecimal address/data input
- 8 function keys: P, L, N, V, M, E, R, G
- 6 seven-segment display units
- Logic and connections for cassette data storage (omitted in this simplified version).

### Organization

The MPU module provides connections for addressing 512 bytes of RAM (4 sockets for MCM6810-type memory chips, 128x8 bits, in the 0x0000–0x01FF range) and 3 KB of ROM (1 socket for an MCM6830-type system ROM starting at address 0xE000, 1Kx8 bits; two sockets for 2708-compatible EPROMs at 0x6000 and 0xC000, 1Kx8 bits). To connect additional memory, one must either use an expansion module connected to the EXORciser interface or implement the modifications proposed here. The memory map for the kit is as follows:

<div align="center"><img src="./images/esp-mem-map.jpg" style="width:25%;height:25%;text-align:center;"></img></div>

Note that the memory block starting at 0x8000 is reserved for memory-mapped I/O. The block at 0xA000 is for an additional 128 bytes of RAM, which the JBUG monitor uses so as not to occupy the memory reserved for the user.

## Documentation

Motorola originally supplied the kit, along with the documentation required for its assembly and programming manuals for the MC6800. The package included the components necessary for a basic system (described in the previous section) as well as the following manuals:
- [MEK6800D2 Manual](http://bitsavers.informatik.uni-stuttgart.de/components/motorola/6800/MEK6800D2_Manual_2ed_1977.pdf): instructions for assembly and basic operation of the kit, including the assembly-language source code for the JBUG program.
- [M6800 Applications Manual](http://bitsavers.informatik.uni-stuttgart.de/components/motorola/6800/M6800_Microprocessor_Applications_Manual_1975.pdf): detailed information on all logic circuits in the M6800 family, descriptions of potential applications, implementation examples using MC6800 assembly-language programs, and circuit diagrams. - [M6800 Programming Manual](http://bitsavers.informatik.uni-stuttgart.de/components/motorola/6800/Motorola_M6800_Programming_Reference_Manual_M68PRM(D)_Nov76.pdf): Information regarding the programming of the MC6800 processor.

Additionally, the following books are available as references for the MC6800 processor:
- American Microsystems. _AMI6800 Assembly Language Programming Manual_.
- Bishop, R. _Bases de los Microprocesadores y el 6800_ [Fundamentals of Microprocessors and the 6800]. 1st ed. Arbó. 1992.
- Leventhal, L.A. _Microcomputer Experimentation with the Motorola MEK6800D2_. Prentice Hall. 1981. Available at [bitsavers](http://bitsavers.informatik.uni-stuttgart.de/components/motorola/6800/Leventhal_-_Microcomputer_Experimentation_with_the_Motorola_MEK_6800D2_.pdf).
- Perdue, T. _Micro Maestro - A Musical Review of Motorola's MEK6800D2_. Kilobaud No. 13, 01/1978.
- Southern, R.W. _Programming the 6800 Microprocessor_. 1977. Available at [bitsavers](http://bitsavers.informatik.uni-stuttgart.de/components/motorola/6800/Southern_Programming_The_6800_Microprocessor_1977.pdf).

## Experiments
- Functional replica of the keyboard/display module. [Here](./display.md).
- RAM memory test program. [Here](./memtest.md).
- RAM expansion to 8.5 KB and 32 KB. [Here](./ramex.md). - Sound generation on AM radio. [Here](./sound.md).
- Connecting the MC6847 circuit for display on a monitor. [Here](./video.md).
