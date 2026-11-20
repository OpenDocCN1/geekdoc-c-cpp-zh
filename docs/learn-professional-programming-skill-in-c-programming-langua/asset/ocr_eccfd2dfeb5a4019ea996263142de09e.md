# Index registers

The microprocessor or CPU contains the following two types of index registers:

+   - Source Index SI
+   - Destination Index DI

# Source Index SI

It is a 16-bit register that is used for the indexed, based indexed and register indirect addressing, as well as a source data address in strings manipulation instructions.

# Destination Index DI

It is a 16-bit register that is used for the indexed, based indexed and register indirect addressing, as well as a destination data address in strings manipulation instructions.

# Pointer Registers

The microprocessor or CPU contains the following types of pointer registers:

+   - Stack Pointer SP
+   - Base Pointer BP
+   - Instruction Pointer IP

# Stack Pointer SP

It is a 16-bit register that points to the program stack. When the execution of a program is interrupted then this register stores the status of the interrupted program and the current values of all registers in the stack and it holds the top position of the stack. When new values are pushed into the stack then it increments the top position of the current stack while when values are popped from the current stack then it decrements the top position of the stack.

# Base Pointer BP

It is a 16-bit register pointing to data in the stack segment. BP register is usually used for the based, based indexed or register indirect addressing.