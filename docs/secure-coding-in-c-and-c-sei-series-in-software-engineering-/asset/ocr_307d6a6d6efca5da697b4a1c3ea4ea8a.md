| From | To | Method | Potential Consequence |
|---|---|---|---|
| signed char | short | Sign-extend | Always safe |
| char | long | Sign-extend | Always safe |
| char | unsigned char | Preserve pattern; high-order bit loses function as sign bit | Misinterpreted data |
| char | unsigned short | Sign-extend to short; convert short to unsigned short | Misinterpreted data |
| char | unsigned long | Sign-extend to unsigned long; convert long to unsigned long | Misinterpreted data |
| short | signed char | Preserve low-order byte (8 bits) | Lost data |
| short | long | Sign-extend | Always safe |
| short | unsigned char | Preserve low-order byte (8 bits) | Lost or misinterpreted data |
| short | unsigned short | Preserve bit pattern; high-order bit loses function as sign bit | Misinterpreted data |
| short | unsigned long | Sign-extend to long; convert long to unsigned long | Misinterpreted data |
| long | signed char | Preserve low-order byte (8 bits) | Lost data |
| long | short | Preserve low-order word (16 bits) | Lost data |
| long | unsigned char | Preserve low-order byte (8 bits) | Lost or misinterpreted data |
| long | unsigned short | Preserve low-order word (16 bits) | Lost or misinterpreted data |
| long | unsigned long | Preserve pattern; high-order bit loses function as sign bit | Misinterpreted data |

# Conversion Implications

Implicit conversions simplify C language programming. However, conversions have the potential for lost or misinterpreted data. Avoid conversions that result in

+   - Loss of value: conversion to a type where the magnitude of the value cannot be represented
+   - Loss of sign: conversion from a signed type to an unsigned type resulting in loss of sign

The only integer type conversion guaranteed to be safe for all data values and all conforming implementations is to a wider type of the same signedness.

# 5.4. Integer Operations

Integer operations can result in exceptional condition errors such as overflow, wrapping, and truncation. Exceptional conditions occur when the product of an operation cannot be represented in the type resulting from the operation. Table 5.10 indicates which exceptional conditions are possible when performing operations on integral values. Not included are errors caused by the usual arithmetic conversions that are applied when balancing operands to a common type.

# Table 5.10. Exceptional Conditions