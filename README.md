# 8-bit CPU in Logisim Evolution

An 8-bit CPU built in Logisim Evolution 3.9.0 for my Computer Architecture course (A+). The control unit is **hardwired**: control signals come straight from combinational logic driven by the opcode and a step counter, with no ROM or microcode.

![Main circuit](main.png)

## Specifications

- 8-bit data path; RAM with 8-bit addresses and 8-bit width
- Instruction word: 4-bit opcode + 4-bit operand, 15 instructions
- Up to 7 micro-steps per instruction (T0 to T6), driven by a step counter
- Registers: PC, MAR, MBR, IR, an accumulator, and four 8-bit general-purpose registers (A, B, C, D)
- ALU operations: ADD, SUB, AND, OR, NOT, SHL, SHR
- Flags: negative, zero, overflow (they persist until changed by a flag-modifying instruction)
- RAM is accessed through the MAR; programs are loaded manually with address and data DIP switches

## What's inside

The `.circ` file contains these circuits:

`main` · `ALU` · `ACCUMULATOR` · `FLAGREGISTER` · `CLK` · `PC` · `GENERAL_PURPOSE_REGISTER` · `MAR` · `mbr` · `Instruction_Register2` · `step_counter` · `Stack` · `frame_buffer`

## My contribution

- I designed the **hardwired control unit** and the **instruction register** by hand.
- * Other modules (ALU, registers, stack, and frame buffer) were developed collaboratively by team members.

## Instruction set

| Mnemonic | Opcode | Operand | Description |
|----------|--------|---------|-------------|
| NOP | 0000 | | No operation |
| LDI | 0001 | AAAA | Load immediate value into the accumulator |
| STORE_ACC | 0010 | AAAA | Store the accumulator at the memory address in the operand |
| LDA | 0011 | AAAA | Load the accumulator from the memory address in the operand |
| ADD | 0100 | | Add register A to the accumulator |
| SUB | 0101 | | Subtract register A from the accumulator |
| AND | 0110 | | Bitwise AND of register A and the accumulator |
| OR | 0111 | | Bitwise OR of register A and the accumulator |
| NOT | 1000 | | Invert the accumulator |
| SHL | 1001 | | Shift the accumulator left by 1 bit (multiply by 2) |
| SHR | 1010 | | Shift the accumulator right by 1 bit (divide by 2) |
| IN | 1011 | | Read the input register into the accumulator |
| OUT | 1100 | | Write the accumulator to the output register |
| JUMP | 1101 | AAAA | Set the PC to the address in the operand |
| (unused) | 1110 | | Reserved |
| HALT | 1111 | | Stop the CPU |

## Design notes: hardwired control

- Each control signal is a logic function of the opcode and the current step (T0, T1, ...).
- Every instruction starts with the same fetch: `T0: MAR <- PC`, then `T1: IR <- Memory[MAR], PC <- PC + 1`.
- Pros: fast, small, and easy to trace signal by signal.
- Cons: harder to change than microcode, because adding an instruction means redesigning logic.

## How to run

1. Install [Logisim-evolution](https://github.com/logisim-evolution/logisim-evolution) 3.9.0 (the file was saved with that version).
2. Open `ComARCPROJFINAL.circ` and select the `main` circuit.
3. Load a program manually: with manual loading enabled, set the address and data DIP switches and pulse the manual clock to write each byte into RAM.
4. Enable the clock to run it.

## Possible next step

- A microcoded control unit (ROM-based), then compare it with this hardwired design for speed and flexibility.

## Author

Alexander Hussein: Electronics & Communication Engineering, Addis Ababa University.
