# New Keyboard/Display Module

The original design for the keyboard module is specified in the kit's user manual. For testing purposes, it was decided to use a 9x15 cm prototyping board. A reproduction of the module's schematic diagram, as provided by Motorola, is included below:

<div align="center"><img src="https://github.com/user-attachments/assets/02cda631-f32b-4b5f-a14f-8a907f605bf4" style="width:75%;height:75%;text-align:center;"></img></div>

The figure above can be divided into two main functional sections. The first occupies the upper part of the diagram and corresponds to the kit's interface with the keyboard and the 7-segment display modules. The lower part of the schematic corresponds to the connection for a cassette recorder used for data storage.

It was decided to completely remove the section responsible for communication with the recorder, effectively reducing the circuit by half. Upon analyzing the resulting circuit, it can be seen that—although it may still appear to contain a large number of components—the functionality is simple and can be simplified further.

## 7-Segment Control

Each segment is activated or deactivated by a logic signal originating from Port A of the U21 integrated circuit (MC6820) on the MPU module. To protect the circuit, a simple design is used, consisting of a PNP transistor (MPS2907) and three resistors: a 10kΩ pull-up resistor, a 4.7kΩ resistor at the base, and a 68Ω resistor at the output to protect the LED within the segment. The following figure shows this section of the schematic:

<div align="center"><img src="https://github.com/user-attachments/assets/406c6c79-e567-4944-a781-c2e0905fa1b6" style="width:20%;height:20%;text-align:center;"></img></div>

To analyze the operation of this circuit, we refer to the kit's user manual. At the end of the JBUG listing (page A1-14), the definitions for the 7-segment patterns for each digit (0–F) are provided; these are summarized in the figure below:

<div align="center"><img src="https://github.com/user-attachments/assets/767abb83-e3bd-4341-ba4f-3c2399e581d1" style="width:70%;height:70%;text-align:center;"></img></div>

It is easy to see that the binary patterns are "inverted" relative to what is observed on the display. This is because the keypad module uses common-cathode displays, where a digit is selected by applying a logic-low level to the `CC` input, and individual segments are selected by setting their corresponding inputs to a logic-high level. It follows that the control circuits using PNP transistors act as logic inverters.

A TTL integrated circuit that performs this function is the 74240, an 8-bit inverting buffer/driver. Since it is an 8-bit device, one inverter remains unused. While this could be considered a "waste" of transistors, it is insignificant when compared to the savings in terms of component count, complexity, and the overall size of the final circuit. Another alternative would have been to use a 7404, which contains six inverters in a single package. However, since 7 are required, the last one would need to be constructed using a circuit like the one suggested by Motorola, which adds complexity to the design given the limited space available.

Additionally, the LED protection resistors were replaced with 180Ω resistors—a value recommended for this application. Pull-up resistors were omitted to reduce the component count. The resulting circuit is shown in the figure below:

<div align="center"><img src="https://github.com/user-attachments/assets/a270863f-bf83-47ff-970e-6dba3eb1105e" style="width:70%;height:70%;text-align:center;"></img></div>

A decoupling capacitor was added to the power supply line of the 74240 IC. It should also be noted that 4-digit display modules with a non-standard pinout were used; these were simply the modules available at the time the board was built. As the specific technical characteristics of these components were unknown, the pinout was determined experimentally, and this information was then used to establish the connections shown in the schematic above.

## Digit/Keyboard Row Selection

For the selection of digits and keyboard rows, the original design employs three MC75452 integrated circuits, each containing a pair of NAND gates designed for driving external devices. Note that for these gates, one input is tied to a logic high level, while the other is connected to Port B of component U21 on the MPU module. Looking at the truth table for a NAND gate, it can be seen that this configuration functions as a logic inverter:

<div align="center"><img src="https://github.com/user-attachments/assets/05c9a0ef-90ff-431e-a25f-117a72350d42" style="width:20%;height:20%;text-align:center;"></img></div>

Since there are six digits on the display and six rows on the keypad, it was decided to replace these three integrated circuits with a single 7404 IC, which contains six logic inverters and also serves as a buffer for controlling simple devices such as LEDs. To make the circuit more robust, a 7406 could be used instead of a 7404; it is functionally equivalent but supports higher output current.

As with the 74240, a decoupling capacitor is placed on the power supply line for the 7404. Motorola recommends one 0.1µF decoupling capacitor for every three integrated circuits; however, since there are only three ICs in total, it was decided to use one capacitor for each IC. The resulting circuit is shown in the figure below:

<div align="center"><img src="https://github.com/user-attachments/assets/8ef8e5e7-ff0a-4323-a7ae-90da92ab8ccf" style="width:85%;height:85%;text-align:center;"></img></div>

Note that the `P` and `L` keys have been omitted from the schematic. These were used for cassette recording and reading commands, respectively. Since this functionality has been removed, it was deemed appropriate to also remove the corresponding keys to prevent any potential system errors that might arise from attempting to interact with a non-existent peripheral.

## Keypad Column Selection

To determine which key is pressed at any given moment, Motorola uses a single MC14539 integrated circuit. This is a dual 4-channel selector—that is, it allows for the selection of one out of four inputs. It is functionally equivalent to the 74153; the latter was used here as it is easier to source. The original schematic was followed in this case:

<div align="center"><img src="https://github.com/user-attachments/assets/b6bb7281-6ad2-4e2d-b49b-6cd74228d096" style="width:30%;height:30%;text-align:center;"></img></div>

Note that the input connections to the integrated circuit correspond to the four keyboard columns—`COL1`, `COL2`, `COL3`, and `COL4`—with the specific column to be read being determined by the signals connected to terminals `PB6` and `PB7` of integrated circuit U21 on the MPU board. Also linked to this component is the output `Za`, which represents the logic value present in the column selected via `S0` and `S1`. The `Za` output is connected to pin `PA7` of U21. This is why `PA7` is held low when writing the digit patterns for the display.

## Implementation

To implement the keyboard, a two-board setup was chosen. The main board houses the keyboard and display, along with the necessary supporting electronics. It connects via a 20-conductor ribbon cable to an adapter module, which allows the keyboard to be interfaced with the MPU without requiring the 50-pin edge connector originally proposed by Motorola.

The adapter board mounts onto the U21 socket on the MPU module and includes a 20-pin connector for the keyboard. This same connection also provides power—+5V and ground—to the MPU. The adapter features a socket for a 4-pin Berg-style connector, offering a more secure way to supply power to the MPU than by using the power connections on U21 itself. This board is shown in the following figure:

<div align="center"><img src="https://github.com/user-attachments/assets/b2f117d8-6fd7-49af-a511-35797e052f71" style="width:30%;height:30%;text-align:center;"></img></div>

It can be seen that the adapter module is installed directly into the socket reserved for the MC6820 integrated circuit, which is, in turn, installed onto the adapter. The ribbon cable connecting the MPU to the keypad is also visible.

Following the circuit diagrams explained in the previous sections, a prototype was built on a 9x15 cm perforated board. The result is shown in the following figure:

<div align="center"><img src="https://github.com/user-attachments/assets/e3570199-fadc-4905-a605-2bf2cd01ad07" style="width:30%;height:30%;text-align:center;"></img></div>

## Functional Test

To validate the proposed design, the components are connected as follows:
- The adapter module is connected at position U21 on the MPU module, with the power connection oriented toward the reset switch. Alternatively, the MC6820 can be connected to the adapter, with pin 1 facing the power connection. The adapter is then connected following the original orientation of U21.
- The ribbon cable is connected with pin 1 (marked in red) pointing toward the bottom of the board; alternatively, you can use the second yellow circle as a guide, or ensure the notch on the connector is facing the MC6820 integrated circuit. - The MPU power supply is connected using a power cable similar to that of a 3.5" floppy disk drive, with the red wire (+5V) positioned toward the left end of the module, or with the connector's notch facing upward.
- On the keyboard board, the ribbon cable should be connected so that pin 1 points toward the bottom of the keyboard, or by following the yellow circle.
- The power supply for the entire system is connected to the keyboard in the same way.
