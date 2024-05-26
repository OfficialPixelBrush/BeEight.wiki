The Instruction set of the B8 is as follows.

| #   | Instruction | Meaning    | Immediate (bit3 low) | Pointed (bit3 high) | Address             |
| --- | ----------- | ---------- | -------------------- | ------------------- | ------------------- |
| 0/8 | LD          | Load       | `A = op2`            | `A = [IDX]`         | `A = [op]`          |
| 1/9 | ST          | Store      | `IDX++`              | `[IDX] = A`         | `[op] = A`          |
| 2/A | ADD         | Add        | `A = A + op2`        | `A = A + [IDX]`     | `A = A + [op]`      |
| 3/B | SL/SR/NAND  | Bitops     | `A = A bitop op2`    | `A = A bitop [IDX]` | `A = A nand [op]`   |
| 4/C | CMP         | Compare    | `C = A ? op2`        | `C = A ? [IDX]`     | `[op] = IDX`        |
| 5/D | SPC         | Store PC   | `IDX = [op]`         | "                   | `[op] = PC`         |
| 6/E | JP          | Jump       | `PC = op`            | "                   | `PC = [op]`         |
| 7/F | JPC         | Jump Cond. | `PC = op (1 ? c)`    | "                   | `PC = [op] (1 ? c)` |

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

This instruction serves to store data from the Accumulator to a desired memory location. The provided Address can also be used as a Pointer to another Address.

## ADD
This instruction adds either the immediate or the contents of the pointed at memory location onto the Accumulator. If the resulting value is larger than 0xFF, it'll result in the Conditional Flag being set. If not, the conditional flag will be reset. This instruction will also update the ALU Buffer.

## SL/SR/NAND
| #   | Opcode | Operation                    |
| --- | ------ | ---------------------------- |
| 0   | SL     | Shifts the Accumulator Left  | 
| 1   | SR     | Shifts the Accumulator Right |

What operation is done is decided via the lowest Bit of the first Byte.
Both Operations Shift the current value of the Condition Flag into the remaining Bit.

In the addressing mode, NAND is used.

## CMP
(**C**o**MP**are)

This instruction is used to set or reset the conditional flag, based on several conditions.
The compare mode is provided by the non-instruction nybble of the first byte.

| #   | Bit0 = 0            | Bit0 = 1             |
| --- | ------------------- | -------------------- |
| 0/1 | Sets Condition Flag | Reset Condition Flag |
| 1/4 | Sets if A == value  | Sets if A != value   |
| 2/5 | Sets if A < value   | Sets if A >= value   |
| 3/7 | Sets if A > value   | Sets if A <= value   | 

The number `value`, in this case, represents either an immediate Value or the current contents of the ALU Buffer. All comparisons are done with the Accumulator.

Examples:
`CMP GREQ,15` will check if the contents of the Accumulator are greater than or equal to the immediate 15.
`CMP EQ` will check if the contents of the Accumulator are equal to the contents of the ALU Buffer.

## SPC
(**S**tore **P**rogram **C**ounter)

This instruction stores the Program Counter at the specified location. The provided Address can also be used as a Pointer to another Address.

## JP
(**J**um**P**)

This instruction writes the immediate, or the value the immediate points to, onto the Program Counter.

## JPC
(**J**um**P** **C**onditional)

This instruction acts exactly like JP, except it checks for the status of the Conditional Flag. It will only jump if the Flag is raised.

# Full Instruction Set Table
| #   | #2        | Mnemonic | Name                           | Syntax           |
| --- | --------- | -------- | ------------------------------ | ---------------- |
| 0   | OP        | LD       | Load Accumulator               | `LD 0x55`        |
| 1   | 0         | INX      | Increment Index                | `INX`            |
| 2   | OP        | ADD      | Add with Immediate             | `ADD 0x01`       |
| 3   | 0         | SL       | Shift Left                     | `SL`             |
| 3   | 1         | SR       | Shift Right                    | `SR`             |
| 2   | 2         | NAND     | Nand with Immediate            | `NAND 0x55`      |
| 4   | 0-7       | CMP      | Compare with Immediate         | `CMP cond,0x55`  |
| 5   | ADDR      | LDX      | Load Index                     | `LDX [0xFFE]`    |
| 6   | ADDR      | JP       | Jump                           | `JP 0x14F`       |
| 7   | ADRR      | JPC      | Jump Conditionally             | `JPC 0x612`      |
| 0   | idx       | LD       | Load into Accumulator          | `LD [IDX]`       |
| 1   | idx       | ST       | Store via Index                | `ST [IDX]`       |
| 2   | idx       | ADD      | Add via Index                  | `ADD [IDX]`      |
| 3   | idx + 0   | SL       | Shift Left                     | `SL`             |
| 3   | idx + 1   | SR       | Shift Right                    | `SR`             |
| 2   | idx + 2   | NAND     | Nand via Index                 | `NAND [IDX]`     |
| 4   | idx + 0-7 | CMP      | Compare via Index              | `CMP cond,[IDX]` |
| 8   | ADDR      | LD       | Load from Address              | `LD [0x555]`     |
| 9   | ADDR      | ST       | Store to Address               | `ST [0x333]`     |
| A   | ADDR      | ADD      | Add from Address               | `ADD [0x514]`    |
| C   | ADDR      | STX      | Store Index                    | `STX [0x555]`    |
| D   | ADDR      | SPC      | Storage Program Counter        | `SPC [0xFFE]`    |
| E   | ADDR      | JP       | Jump via Address               | `JP [0x123]`     |
| F   | ADDR      | JPC      | Jump Conditionally via Address | `JPC [0x123]`    |