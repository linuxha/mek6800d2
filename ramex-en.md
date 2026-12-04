# Memory Expansion

## Theory

The MEK6800D2 kit supports up to 512 bytes of user RAM, available in the 0x0000–0x01FF range. It also provides several 8KB regions for expansion: 0x2000–0x3FFF and 0x4000–0x5FFF. This results in a total supported memory capacity of 16.5KB. Motorola allows these optional ranges to be selected using the 2/3 and 4/5 control signals; consequently, adding an 8KB module to each is straightforward, following the instructions provided in [AN-0771](https://bitsavers.computerhistory.org/components/motorola/_appNotes/AN-0771_MEK6800D2_Microcomputer_Kit_System_Expansion_Techniques.pdf).

To ensure the user-accessible RAM region remains contiguous, the 8KB bank must be remapped to the 0x0000–0x1FFF range, while the kit’s internal RAM must be relocated to 0x2000–0x21FF. Many of the signals described in the Motorola application note are intended for scenarios where multiple peripherals are connected to the EXORbus. Since this expansion is being implemented directly on the system board, those signals are not used; instead, the address, data, and memory-bank selection lines are taken directly from the system bus—bypassing the EXORbus buffers and transceivers.

The kit’s manual recommends disconnecting the RAM control line from integrated circuit U7 (pin 4) and connecting that terminal to VCC to facilitate expansion via an external memory board. Because the RAM expansions in this case will be internal to the kit, this circuit modification will not be performed. ## Relocating the Internal RAM

The original RAM from the kit is relocated to the 0x2000–0x21FF address range. To achieve this, a 3-pin header is installed in the prototyping area provided on the kit's circuit board. This header is connected as follows:

- The top pin (closest to the edge of the board) is connected to the /RAM line.
- The center pin is connected to the selection line for the kit's MC6810 integrated circuits.
- The bottom pin is connected to the 2/3 control line at the output of the 74155 integrated circuit (U11).

Since the RAM control line is hardwired directly to the memory chips, the circuit board trace must be cut so that these chips can be selected via this configuration input. By placing a jumper between the center pin and either of the outer pins, the memory bank where these 512 bytes are located can be selected.

To verify that the circuit is functioning correctly, a memory test program is used, with the address range configured appropriately. Proper operation is confirmed when the end address matches the current address.

## Adding 8KB of RAM

Adding an 8KB memory bank requires further modifications to the main circuit board. A socket must be installed to accommodate the memory chip, and all necessary data and address lines—as well as the selection lines—must be wired. The chosen component is a 61C64, an 8K x 8-bit static RAM (SRAM) module. The data and address lines are connected to the corresponding points on the kit (not the EXORbus; these are the same points used by other kit components, such as the ROM, RAM, I/O, etc.).

The circuit selection logic depends on the specific module chosen. In this specific case, the IS61C64AH-12 integrated circuit was used, with the following pinout:

<div align="center"><img src="https://github.com/user-attachments/assets/8153d12f-c7b3-41fe-b34c-5f9d122a425e" style="width:60%;height:60%;text-align:center;"></img></div>

And it operates according to the following truth table:

<div align="center"><img src="https://github.com/user-attachments/assets/ecf85f64-e150-4679-a6db-1d8abeb31b8e" style="width:70%;height:70%;text-align:center;"></img></div>

To select the integrated circuit, the following connections were made:
- /CE1 is connected to the /RAM selection line (active-low)
- CE2 is connected to the DBE line (active-high)
- /OE is connected to /RAM (active-low)
- /WE is connected to R/W (active-low)

Additionally, a 100nF capacitor is connected for decoupling. The final circuit schematic is as follows:

<div align="center"><img src="https://github.com/user-attachments/assets/10a27cc2-55aa-49dc-9ef5-e7b78fbc75d2" style="width:45%;height:45%;text-align:center;"></img></div>

The kit is modified as follows:

<div align="center"><img src="https://github.com/user-attachments/assets/a484dae6-e171-4eb9-9fae-851ad3ba77f5" style="width:40%;height:40%;text-align:center;"></img></div>

## Even more RAM

You can continue adding memory by following this same principle. The maximum capacity that can be reached is 16.5 KB: two 8 KB banks plus the 512 bytes from the original kit. The memory range would then be 0x0000–0x41FF.

Another alternative for adding even more RAM would be to remove the 512 bytes of RAM and the 128 bytes of STACK (a total of five MC6810 chips) and replace them with a single 32 KB integrated circuit, along with additional logic to enable access to the 0x0000, 0x2000, 0x4000, and 0xA000 ranges. In principle, this seems like an added complication for the purpose of increasing memory.
