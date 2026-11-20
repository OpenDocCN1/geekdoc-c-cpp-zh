# Instruction Pointer IP

It is a 16-bit register.

# Combination of Segment and Pointer Registers

Some time the segment and pointer registers are combined together to store the far addresses. Following are some combination of segment and pointer registers:

# CS:IP (Code Segment: Instruction Pointer)

This combination of registers points to the next machine-language instruction in memory that is to be executed by the processor.

# DS: SI (Data Segment: Source Index)

This combination of registers points to a byte or word in the data segment register. It is used to specify the start of a string of bytes or words.

# ES: DI (Extra segment: Destination index)

This combination of registers specifies the destination address to which a string of bytes or words will be copied from DS: SI.

# The FLAGS Registers

The flags registers are used to store the information for the processor use. They also give information about the current interrupt either the current interrupt has successfully executed or not. There are different types of FLAGS registers such as carry flag CF), Parity Flag (PF), Auxiliary carry flag (AF), Zero flag (ZF), Sign flag (SF), Trap flag (TF), Interrupt flag (IF), Direction flag (DF), and Overflow flag (OF). The carry flag (CF) is set when a mathematical operation experiences a carry in the last bit. The interrupt flag (IF) is set when processor recognizes interrupt signals etc.

# Interrupts

An interrupt is a signal from a hardware device attached to a computer system, from a user or from a software application to the processor that affects the current running process or program and requests to the processor to give an immediate response and stops