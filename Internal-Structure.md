This section describes some of the different sections the Processor contains.

# Diagram
![beEight_05_labels](https://github.com/OfficialPixelBrush/BeEight/assets/23031327/bff445fc-508a-4fcb-abb9-18e98f864ce9)

# Program Counter
The Program/Address Counter is responsible for keeping track which part of memory is currently being accessed. This Counter is 12 Bits wide, and can thus point at 4096 distinct 8-Bit values, which it can interpret as either instructions or data.

## Program Counter Storage
Alongside the Program Counter, there exists the Program Counter Storage or PCS for short. The PCS Register is responsible for storing the current state of the Program Counter and restoring it later on. This register is exclusively used for the Address Mode.

# Control Unit
The I/O Control Unit is responsible for executing the computers Microcode, and deciding which Registers output to the internal or external Databus. This is achieved with the signals detailed on the [Microcode](Microcode) Page.
The current instruction is loaded by the microcode, and then stepped through by the Instruction Counter, then decoded into the individual source and destination registers by a pair of demultiplexers.

# Registers
There exist a few other registers inside the Processor besides the Program Counter and PCS.

## Primary and Secondary Buffer
These serve as a temporary storage, for holding onto the current instruction and operands. 
## Accumulator
The main register of the processor. It is the final destination for all Load and Artihmetic Operations.

## ALU Buffer
This is a temporary register, used to buffer the result of the ALU, to prevent a race condition, where the ALU updates it's outputs, as the Accumulator is overwritten with the result of the artithmetic operation.

# Arithmetic Logic Unit
The Arithmetic Logic Unit, ALU for short, is responsible for handling the arthimetic operations of the Processor. In this case, this is limited to addition, and NANDing.

# Conditional Flag and Compare
Grouped with the ALU exists the Conditional Flag. It is where the carry of an addition goes, but also where the result of a Compare Instruction goes.