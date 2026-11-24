# Bytecode

The bytecode for a method (or for a constructor or a class initializer) appears in an entry in the class file's method table. It is accompanied by the following:

+   - An indication of the number of local variables, including parameters
+   - The maximum depth required in the operand stack
+   - A table of exception handler information, each entry of which indicates
+     - The bytecode range covered by this handler
+     - The address (index in the code) of the handler itself
+     - The type of exception caught (an index into the constant pool)
+   - Optional information for debuggers: specifically, a table mapping bytecode addresses to line numbers in the original source code and/or a table indicating which source code variable(s) occupy which JVM local variables at which points in the bytecode.

# Instruction Set

Java bytecode was designed to be both simple and compact. Orthogonality was a strictly secondary concern. Every instruction begins with a single-byte opcode. Arguments, if any, occupy subsequent bytes, with values given in big-endian order. With two exceptions, used for switch statements, arguments are unaligned, for compactness. Most instructions, however, actually don't need an argument. Where hardware performs arithmetic at values in named registers, bytecode pops arguments from, and pushes result to, the operand stack of the current method frame. Moreover, even loads and stores can often use a single byte. There are, for example, special one-byte integer store instructions for each of the first four entries in the local variable array. Similarly, there are special instructions to push the values -1, 0, 1, 2, 3, 4, and 5 onto the operand stack.

As of Java 8, the JVM defines 205 of the 256 possible opcode values. Five of these serve special purposes (unused, nop, debugger breakpoints, implementation dependent). The remainder can be organized into the following categories:

+   - **Load/store:** move values back and forth between the operand stack and the local variable array.
+   - **Arithmetic:** perform integer or floating point operations on values in the operand stack.
+   - **Type conversion:** "widen" or "narrow" values among the built-in types (byte, char, short, int, long, float, and double). Narrowing may result in a loss of precision but never an exception.
+   - **Object management:** create or query the properties of objects and arrays; access fields and array elements.
+   - **Operand stack management:** push and pop; duplicate; swap.
+   - **Control transfer:** perform conditional, unconditional, or multiway branches (switch).