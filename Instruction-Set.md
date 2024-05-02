The Instruction set of the B8 is as follows.

| #   | Instruction | Meaning    | Immediate          | Address               |
| --- | ----------- | ---------- | ------------------ | --------------------- |
| 0/8 | LD          | Load       | A = op2            | A = \[op\]            |
| 1/9 | ST          | Store      | op2 = A            | \[op\] = A            |
| 2/A | ADD         | Add        | A = A + op2        | A = A + \[op\]        |
| 3/B | NAND        | Nand       | A = A **nand** op2 | A = A **nand** \[op\] |
| 4/C | CMP         | Compare    | C = A **cond** op2 | C = A **cond** ALU    | 
| 5/D | SPC         | Store PC   | -                  | \[op\] = PC           |
| 6/E | JP          | Jump       | PC = op            | PC = \[op\]           |
| 7/F | JPC         | Jump Cond. | PC = op (1 ? C)    | PC = \[op\] (1 ? C)   |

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
This instruction adds either the immediate or the contents of the pointed at memory location onto the Accumulator. If the resulting value is larger than 0xFF, it'll result in the Conditional Flag being set. If not, the conditional flag will be reset. This instruction will also update the ALU Buffer.

## NAND
This instruction NAND either the immediate or the contents of the pointed at memory location with the Accumulator, then store the result of this into the Accumulator once again. This instruction will also update the ALU Buffer.

## CMP
(**C**o**MP**are)

This instruction is used to set or reset the conditional flag, based on several conditions.
The compare mode is provided by the non-instruction nybble of the first byte.

| #   | Bit0 = 0            | Bit0 = 1             |
| --- | ------------------- | -------------------- |
| 0/1 | Sets Condition Flag | Reset Condition Flag |
| 2/3 | Sets if A == value  | Sets if A != value   |
| 4/5 | Sets if A < value   | Sets if A >= value   |
| 6/7 | Sets if A > value   | Sets if A <= value   | 
| 8/9 | Sets if Dev0 == 1   | Sets if Dev0 != 1    |
| A/B | Sets if Dev1 == 1   | Sets if Dev1 != 1    |
| C/D | Sets if Dev2 == 1   | Sets if Dev2 != 1    |
| E/F | Sets if Dev3 == 1   | Sets if Dev3 != 1    |

The number `value`, in this case, represents either an immediate Value or the current contents of the ALU Buffer. All comparisons are done with the Accumulator.

Examples:
`CMP GREQ,15` will check if the contents of the Accumulator are greater than or equal to the immediate 15.
`CMP EQ` will check if the contents of the Accumulator are equal to the contents of the ALU Buffer.

## SPC
(**S**ore **P**rogram **C**ounter)

This instruction stores the Program Counter at the specified location.

## JP
(**J**um**P**)

This instruction writes the immediate, or the value the immediate points to, onto the Program Counter.

## JPC
(**J**um**P** **C**onditional)

This instruction acts exactly like JP, except it checks for the status of the Conditional Flag. It will only jump if the Flag is raised.