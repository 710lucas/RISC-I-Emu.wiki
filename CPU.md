# RISC-I CPU

The RISC-I CPU is the module that contains the logic to execute the instructions.

The CPU fetches instructions from the memory and communicate with the BUS.

## CPU Structure

The CPU has 3 main attributes

1. Program Counter (PC)

    The PC is responsible to hold the memory location for the next instruction to be executed.

    After each cycle it is incremented by 6 (each instruction is composed of 6 bytes).

2. Registers

    Registers is where temporary data that the instructions will use is held. 
    
    There are 32 registers, ranging from 0x00 to 0x1F

3. System bus

    The CPU communicates directly to the system bus, making it possible to interact with other bus modules trough some instructions.


