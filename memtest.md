# Memory Test

The program described by the following flowchart performs a simple test of the kit's RAM. The start and end pointers are stored in variables, allowing the operator to modify them to test different address ranges. This document assumes a start pointer of `$0000` and an end pointer of `$0200` to test the 512 bytes of RAM included in the standard kit.

<div align="center"><img src="https://github.com/user-attachments/assets/ae4fcadf-f04c-467e-bf97-36b8f5e9491e" style="width:30%;height:30%;text-align:center;"></img></div>

The program begins at the start pointer. It copies this value into index register `X` and uses it to access the memory. The value `$00` is stored at the location indicated by `X`. The program then reads this value back and compares it with the value in accumulator `A`. If the values ​​match, the process is repeated using the pattern `$FF`. If an error occurs, the program halts and returns control to JBUG.

Control is returned to JBUG once the memory test is complete. You can check the address where the test ended by entering `M A026 G`. The first byte of the address will appear on the display; enter `G` to view the second byte. In a fault-free kit, the `CURRENT` address and the `END` address should be identical. If the end pointer differs, the memory map can be used to identify the specific integrated circuit where the fault is located.

The program is entered one byte at a time using the `M` command, starting at memory address `$A023` (for data) and `$A030` (for the program). For example, the first instruction, `LDX INICIO`, is entered using the sequence `A024 M FE G A0 G 24 G`. The kit’s behavior is as follows:
- The address `$A024` is entered, followed by the command `M`.
- The display shows the address `$A024` along with its value (initially unknown).
- The byte `$FE` (the `LDX` instruction) is entered, followed by `G`. This writes the value `$FE` to address `$A024` and advances to the next memory location.
- The display shows the address `$A025` along with its value.
- The byte `$A0` (the first byte of the address `INICIO`) is entered, followed by `G`.
- The display shows the address `$A026` along with its value.
- The byte `$24` (the second byte of `INICIO`) is entered, followed by `G`.

The complete program is provided below, in both MC6800 machine language and assembly language, following the syntax detailed in the kit’s user manual.

```
                ;-----------------------------------
                ; MEK6800D2 MEMORY TEST
                ;
                ; CONSTANTINO A.PALACIO, 2025-03-08
                ;-----------------------------------
A023            ORG            $A023
                ;
                ; RAM POINTERS
                ;
A023  00 00     INICIO  FDB    $0000
A025  00 00     ACTUAL  FDB    $0000
A027  02 00     FIN     FDB    $0200
                ;
                ; MAIN PROGRAM
                ;
A030                    ORG    $A030
A030  FE A0 23  INIPGM  LDX    INICIO
A033  FF A0 25          STX    ACTUAL
                ; LOAD 1ST PATTERN,
                ;   SAVE IT TO MEMORY
A036  86 00     LOOP1   LDA A  #$00
A038  A7 00             STA A  0,X
                ; SEE IF WRITTEN CORRECTLY
A03A  A1 00             CMP A  0,X
A03C  26 11             BNE    FINPGM
                ; REPEAT FOR 2ND PATTERN
A03E  86 FF             LDA A  #$FF
A040  A7 00             STA A  0,X
A042  A1 00             CMP A  0,X
A044  26 09             BNE    FINPGM
                ; CHECK NEXT ADDRESS,
                ;   SEE IF TEST IS DONE
A046  08                INX
A047  FF A0 25          STX    ACTUAL
A04A  BC A0 27          CPX    FIN
A04D  26 E7             BNE    LOOP1
                ;
                ; RETURN TO JBUG
                ;
A04F  3F        FINPGM  SWI
                        END
```

Breakpoints could be set to observe the program's execution. However, since the program is stored in JBUG's RAM, creating breakpoints might overwrite program variables, leading to incorrect results. To clear all breakpoints before loading the program (ensuring the kit is not using that memory area), you can enter `V` at the `-` prompt.

## Comprehensive Test
Another algorithm is designed to verify memory integrity. It employs "dynamic" (self-modifying) code to conserve memory. The functionality is similar: a pattern is written to memory and then read back; if the values ​​do not match, the program halts. Although this algorithm is slower, it verifies every bit at every address within the specified range.

To check the status, verify that the content of `$A043` (the end pointer) matches that of `$A033` (the "dynamic" start pointer).

```
                ;-----------------------------------
                ; MEK6800D2 MEMORY TEST    REV 2
                ;
                ; CONSTANTINO A.PALACIO, 2025-06-11
                ;-----------------------------------
A030            ORG            $A030
A030  86 01     PRGINI  LDA A  #$01         ; INITIAL PATTERN = $01
A032  CE 00 00          LDX    #$0000       ; START ADDRESS = $0000
A035  A7 00     CHKLOP  STA A  0,X
A037  A1 00             CMP A  0,X
A039  26 0C             BNE    PRGFIN       ; RETURN ON ERROR
A03B  49                ROLA
A03C  24 F7             BCC    CHKLOP
A03E  08                INX
A03F  FF A0 33          STX    $A033        ; PRGINI + 3 (SELF-MOD)
A042  8C 22 00          CPX    #$2200       ; END ADDRESS = $2200
A045  26 E9             BNE    PRGINI
A047  3F                SWI                 ; RETURN TO JBUG
                        END
```
