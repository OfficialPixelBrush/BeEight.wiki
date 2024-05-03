The Micro Instruction set of the B8 works as follows.

The Microcode ROM has an 8-Bit Address input, and an 8-Bit Data output, which is put into two 3-bit demultiplexers. This determines which registers are to be affected. The upper nybble determines the destination, while the lower determines the source. 

The registers that're addressed this way are mapped as follows:

| #   | Mnemonic | Name                    |
| --- | -------- | ----------------------- |
| 0   |          | None                    | 
| 1   | m        | External Memory         |
| 2   | pb       | Primary Buffer          |
| 3   | sb       | Secondary Buffer        |
| 4   | a        | Accumulator             |
| 5   | alu      | Arithmetic Logic Unit   |
| 6   | pc       | Program Counter         |
| 7   | pcs      | Program Counter Storage |

# Example Microcode
As an example, the microcode to load an immediate value into the Accumulator looks as follows.
```
om ipb
inc
om ia
inc
nxt
```

Let's talk about each micro instruction step-by-step.

## om ipb
`om ipb` (Output Memory, Input Primary Buffer) enables the read line on the external Memory, and allows it onto the internal Databus. Here it will be latched by the Primary Buffer Register, providing the CPU with the instruction it's supposed to execute, in this case, the Primary Buffer would be set to **0**.

## inc
`inc` (Increment) is a so called **"special"** micro instruction. This refers to any instruction with the highest bit of the input nybble set. This is used for non-input and non-output functions, such as incrementing the program counter, or resetting the instruction counter.

## om ia
`om ia` (Output Memory, Input Accumulator), similar to `om ipb` will load a value from the currently pointed at memory address. As we've incremented the Program Counter in the previous step, we're now looking at a different value, such as `15`.  This value is put onto the internal Databus, and then latched into the Accumulator.

## inc 
Here, we're already preparing the CPU for executing the next instruction, by incrementing the Program Counter one more time.

## nxt
`nxt` (Next) is another special instruction. However, it works a little different than regular special instructions. It is triggered by simply setting the highest bit of the output nybble to high, no matter what other bits may be set. It will immediately reset the Instruction Counter to it's starting value, preparing it for execution of the next instruction the Program Counter is pointing at.

# Full Microcode Table
Thusly, the full Microcode Table has 256 possible states, though only a fraction are only ever used. A condensed version of the full microcode table would look like this:

| #   | Output Mnemonic | Input Mnemonic |
| --- | --------------- | -------------- |
| 0   | -               | -              |
| 1   | om              | im             |
| 2   | opb             | ipb            |
| 3   | osb             | isb            |
| 4   | oa              | ia             |
| 5   | oalu            | ialu           |
| 6   | opc             | ipc            |
| 7   | opcs            | ipcs           |
| 8   | nxt             | -              |
| 9   | nxt             | pcsu           |
| A   | nxt             | -              |
| B   | nxt             | -              |
| C   | nxt             | -              |
| D   | nxt             | cf             |
| E   | nxt             | inc            |
| F   | nxt             | -              |

## pcsu
`pcsu` (Program Counter Storage Upper) is responsible for putting the upper byte of the Program Counter Storage into Memory. Technically, this instruction is written as `opcs im`, however, the special flag is raised to denote that the upper byte should be output, instead of the lower byte.

## ucf
`ucf` (Update Conditional Flag) is responsible for updating the contents of the Conditional Flag Register.

## opcsu
`opcsu` (Output Program Counter Storage Upper) is for outputting the upper byte of the Program Counter Storage Register. This is used primarily for storing the previous Program Counter into Memory.