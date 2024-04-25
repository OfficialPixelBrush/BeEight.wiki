The Instruction set of the B8 is as follows.

| #   | Instruction | Meaning    | Immediate          | Address               |
| --- | ----------- | ---------- | ------------------ | --------------------- |
| 0/8 | LD          | Load       | A = op2            | A = \[op\]            |
| 1/9 | ST          | Store      | -                  | \[op\] = A            |
| 2/A | ADD         | Add        | A = A + op2        | A = A + \[op\]        |
| 3/B | NAND        | Nand       | A = A **nand** op2 | A = A **nand** \[op\] |
| 4/C | JP          | Jump       | PC = op            | PC = \[op\]           |
| 5/D | STP         | Store PC   | -                  | \[op\] = PC           |
| 6/E | JPC         | Jump Cond. | PC = op (1 ? c)    | PC = \[op\] (1 ? c)   |
| 7/F | CMP         | Compare    | C = A **cond** op2 | C = A **cond** [op]   | 

# Structure
Bytes are stored in Big Endian Order.
For example, `ADD [0x123]` would be assembled into `0xA1` and `0x23`.

For most Immediate Instructions, only the second Byte is used, designated by Operand2.
Any remaining Instructions utilize the full 12-Bit Operand.

## LD
(**L**oa**D**)

This instruction is responsible for loading Data into the Accumulator, either via the Immediate Value or via a Pointer.

## ST
(**ST**ore)

This instruction serves to store data from the Accumulator to a desired memory location.

## ADD
This instruction adds either the immediate or the contents of the pointed at memory location onto the Accumulator. If the resulting value is larger than 0xFF, it'll result in the Conditional Flag being set. If not, the conditional flag will be reset.

## NAND
This instruction NAND either the immediate or the contents of the pointed at memory location with the Accumulator, then store the result of this into the Accumulator once again.

## JP
(**J**um**P**)

This instruction writes the immediate, or the value the immediate points to, onto the Program Counter.

## STP
(**ST**ore **P**rogram Counter)

This instruction stores the Program Counter at the specified location.

## JPC
(**J**um**P** **C**onditional)

This instruction acts exactly like JP, except it checks for the status of the Conditional Flag. It will only jump if the Flag is raised.

## CMP
(**C**o**MP**are)

This instruction is used to set or reset the conditional flag, based on several conditions.
The compare mode is provided by the non-instruction nybble of the first byte.

| #   | CMP Mode  | Function                      |
| --- | --------- | ----------------------------- |
| 0   | Set       | Sets Condition Flag           |
| 1   | Reset     | Reset Condition Flag          |
| 2   | Zero      | Sets Condition Flag if A == 0 |
| 3   | Not Zero  | Sets Condition Flag if A != 0 |
| 4   | Equal     | Sets if A == op2              |
| 5   | Not Equal | Set if Carry Flag is A != op2 |
| 6   | Sign      | Sets if highest bit of A == 1 |
| 7   | Not Sign  | Set if highest bit of A != 1  |