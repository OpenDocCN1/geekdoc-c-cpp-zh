```
int value = /* ... */;
unsigned char ch;
ch = (unsigned char)value;
```

Use a mask to cast into a smaller type and deliberately clear the high-order bits:

```
ch = (unsigned char)(value & 0xFF);
```

Visual Studio 2010 also includes a runtime_checks pragma that disables or restores native runtime checks but does not include flags for catching other runtime errors such as overflows.

Unfortunately, runtime error checks do not work in a release (optimized) build.

# The GCC -ftrapv Flag

GCC provides an -ftrapv compiler option that offers limited support for detecting integer overflows at runtime. The GCC runtime system generates traps for signed overflow on addition, subtraction, and multiplication operations for programs compiled with the -ftrapv flag. This trapping is accomplished by invoking existing, portable library functions that test an application's postconditions and call the C library abort() function when results indicate that an integer error has occurred. For example, the following function from the GCC runtime system is used to detect overflows resulting from the addition of signed 16-bit integers:

Click here to view code image

```
1 Wtype __addvsi3(Wtype a, Wtype b) {
2   const Wtype w = a + b;
3   if ((b > 0 ? w < a : w > a))
4     abort();
5   return w;
6 }
```

The two operands are added, and the result is compared to the operands to determine whether an overflow condition has occurred. For __addvsi3(), if b is nonnegative and w < a, an overflow has occurred and abort() is called. Similarly, abort() is called if b is negative and w > a.

The -ftrapv option is known to have substantial problems. The __addvsi3() function requires a function call and conditional branching, which can be expensive on modern hardware. An alternative implementation tests the processor overflow condition code, but it requires assembly code and is nonportable. Furthermore, the GCC -ftrapv flag works for only a limited subset of signed operations and always results in an abort() when runtime overflow is detected. Discussions on how to trap signed integer overflows in a reliable and maintainable manner are ongoing within the GCC community.

# Verifiably In-Range Operations

Verifiably in-range operations are often preferable to treating out-of-range values as an error condition because the handling of these errors has been shown to cause denial-of-service problems in actual applications (for example, when a program aborts). The quintessential example of this incorrect handling is the failure of the Ariane 5 launcher, which resulted from an improperly handled conversion error that caused the processor to be shut down.

A program that detects an imminent integer overflow may either trap or produce an integer result that is within the range of representable integers on that system. Some applications, particularly in embedded systems, are better handled by producing a verifiably in-range result because it allows the computation to proceed, thereby avoiding a denial-of-service attack. However, when continuing to produce an integer result in the face of overflow, the question of what integer result to return to the user must be considered.

The saturation and modwrap algorithms and the technique of restricted-range usage produce integer results that are always within a defined range. This range is between the integer values MIN and MAX (inclusive), where MIN and MAX are two representable integers and MIN is less than MAX.

# Saturation Semantics

Assuming that the mathematical result of the computation is represented by result, Table 5.12 shows the actual value returned to the user.

# Table 5.12. Value Returned to User by result