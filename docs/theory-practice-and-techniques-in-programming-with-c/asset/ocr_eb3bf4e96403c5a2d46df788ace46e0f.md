# Definition

C++ I/O occurs in streams, which are sequences of bytes. If bytes flow from a device like a keyboard, a disk drive, or a network connection etc. to main memory, this is called input operation and if bytes flow from main memory to a device like a display screen, a printer, a disk drive, or a network connection, etc, this is called output operation.

The C language did not build the input/output facilities into the **language**. In other words, there is no keyword like read or write. Instead, it left the IO to the compiler as external library functions (such as printf and scanf in stdio library). The ANSI C standard formalized these IO functions into Standard Input/output package (stdio.h). C++ continues this approach and formalizes IO in libraries such as iostream and fstream.

THEORY

**Language** is the ability to acquire and use complex systems of communication, particularly the human ability to do so, and a language is any specific example of such a system.

![](bbox=[0.397, 0.452, 0.833, 0.639])

# Features

+   - C++ IO is type safe. IO operations are defined for each of the type. If IO operations are not defined for a particular type, compiler will generate an error.
+   - C++ IO operations are based on streams of bytes and are device independent. The same set of operations can be applied to different types of IO devices.