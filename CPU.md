# RISC-I CPU

The RISC-I CPU is the module that contains the logic to execute the instructions.

The CPU fetches instructions from the memory and communicate with the BUS.

-----

## CPU Structure

The CPU has 3 main attributes

**1. Program Counter (PC)**

    The PC is responsible to hold the memory location for the next instruction to be executed.

    After each cycle it is incremented by 6 (each instruction is composed of 6 bytes).

**2. Registers**

    Registers is where temporary data that the instructions will use is held. 
    
    There are 32 registers, ranging from 0x00 to 0x1F

**3. System bus**

    The CPU communicates directly to the system bus, making it possible to interact with other bus modules trough some instructions.

-----

## CPU Cycle

(see cpu.cpp for more information)

Each cycle of the CPU happens in the following order:

1. Fetch instruction from memory
2. Execute instruction
3. Execute instruction in BUS
4. Increments PC by 6

### 1. Fetch instruction from memory

The CPU writes to the BUS requesting a MEMREAD operation, informing that the memory location where the instruction must be fetched is PC.

Then the instruction is loaded into a temporary variable and then its checked to see if it is a valid instruction.

### 2. Execute instruction

The `executeInstruction()` function is executed, with `instruction` as the argument.

The function takes the instruction and finds the value of the operands (firstOp, secondOp, thirdOp).

(TODO: add page explaining about instructions and link here to explain about how operands are loaded)

Then the function enters a switch statement 



