

### Noncompliant Code Example

In this noncompliant code example, a programmer is attempting to fetch four values from a byte array and pack them into the integer variable result. The integer value in this example represents a bit collection, not a numeric value.

```
// b[] is a byte array, initialized to 0xFF
byte[] b = new byte[] {-1, -1, -1, -1};
int result = 0;
for (int i = 0; i < 4; i++) {
  result = ((result << 8) + b[i]);
}
```

In the bitwise operation, the value of the byte array element b[i] is promoted to an int by sign-extension. When a byte array element contains a negative value (for example, 0xFF), the sign-extension propagates 1-bits into the upper 24 bits of the int. This behavior might be unexpected if the programmer is assuming that byte is an unsigned type. In this example, adding the promoted byte values to result fails to result in a packed integer representation of the bytes [FindBugs 2008].

### Noncompliant Code Example

This noncompliant code example masks off the upper 24 bits of the promoted byte array element before performing the addition. The number of bits required to mask the size of byte and int are specified by the JLS. Although this code calculates the correct result, it violates this rule by combining bitwise and arithmetic operations on the same data.

```
byte[] b = new byte[] {-1, -1, -1, -1};
int result = 0;
for (int i = 0; i < 4; i++) {
  result = ((result << 8) + (b[i] & 0xFF));
}
```

### Compliant Solution

This compliant solution masks off the upper 24 bits of the promoted byte array element. The result is then combined with result using a logical OR operation.

```
byte[] b = new byte[] { -1, -1, -1, -1 };
int result = 0;
for (int i = 0; i < 4; i++) {
    result = ((result << 8) | (b[i] & 0xFF));
}
```

### Exceptions

NUM01-EX0: Bitwise operations may be used to construct constant expressions.

```
int limit = 1 << 17 - 1; // 2^17 - 1 = 131071
```

Nevertheless, as a matter of style, it is preferable to replace such constant expressions with the equivalent hexadecimal constants.

```
int limit = 0x1FFFF; // 2^17 - 1 = 131071
```

NUM01-EX1: Data that is normally treated arithmetically may be treated with bitwise operations for the purpose of serialization or deserialization. This is often required for reading or writing the data from a file or network socket. Bitwise operations are also permitted when reading or writing the data from a tightly packed data structure of bytes.

```
int value = /* interesting value */
byte[] bytes = new byte[4];
for (int i = 0; i < bytes.length; i++) {
    bytes[i] = value >> (i*8) & 0xFF;
}
/* bytes[] now has same bit representation as value */
```

### Risk Assessment

Performing bitwise manipulation and arithmetic operations on the same variable obscures the programmer's intentions and reduces readability. This, in turn, makes it more difficult for a security auditor or maintainer to determine which checks must be performed to eliminate security flaws and ensure data integrity. For instance, overflow checks are critical for numeric types that undergo arithmetic operations but less critical for numeric types that undergo bitwise operations.

| Rule | Severity | Likelihood | Remediation Cost | Priority | Level |
|---|---|---|---|---|---|
| NUM01-J | medium | unlikely | medium | P4 | L3 |

### Related Guidelines

- CERT C Secure Coding Standard INT14-C. Avoid performing bitwise and arithmetic operations on the same data
- CERT C++ Secure Coding Standard INT14-CPP Avoid performing bitwise and arithmetic operations on the same data

### Bibliography

- [Steele 1977]

## NUM02-J. Ensure that division and modulo operations do not result in divide-by-zero errors

Division and modulo operations are susceptible to divide-by-zero errors. Consequently, the divisor in a division or modulo operation must be checked for zero prior to the operation.

### Noncompliant Code Example (Division)

The result of the / operator is the quotient from the division of the first arithmetic operand by the second arithmetic operand. Division operations are susceptible to divide-by-zero errors. Overflow can also occur during twos-complement signed integer division when the dividend is equal to the minimum (negative) value for the signed integer type and the divisor is equal to -1. See rule NUM00-J for more information. This noncompliant code example can result in a divide-by-zero error during the division of the signed operands num1 and num2.

```
long num1, num2, result;
/* Initialize num1 and num2 */
result = num1 / num2;
```

### Compliant Solution (Division)

This compliant solution tests the divisor to guarantee there is no possibility of divide-by-zero errors.

```
long num1, num2, result;
/* Initialize num1 and num2 */
if (num2 == 0) {
// handle error
} else {
result = num1 / num2;
}
```

### Noncompliant Code Example (Modulo)

The % operator provides the remainder when two operands of integer type are divided. This noncompliant code example can result in a divide-by-zero error during the remainder operation on the signed operands num1 and num2.

```
long num1, num2, result;
/* Initialize num1 and num2 */
result = num1 % num2;
```

### Compliant Solution (Modulo)

This compliant solution tests the divisor to guarantee there is no possibility of a divide-by-zero error.

```
long num1, num2, result;
/* Initialize num1 and num2 */
if (num2 == 0) {
// handle error
} else {
result = num1 % num2;
}
```

### Risk Assessment

A division or modulo by zero can result in abnormal program termination and denial of service (DoS).

| Rule | Severity | Likelihood | Remediation Cost | Priority | Level |
| :--- | :--- | :--- | :--- | :--- | :--- |
| NUM02-J | low | likely | medium | P6 | L2 |

### Automated Detection

Automated detection exists for C and C++ but not for Java yet.

### Related Guidelines

| Standard | Reference |
| :--- | :--- |
| CERT C Secure Coding Standard | INT33-C. Ensure that division and modulo operations do not result in divide-by-zero errors |
| CERT C++ Secure Coding Standard | INT33-CPP. Ensure that division and modulo operations do not result in divide-by-zero errors |
| MITRE CWE | CWE-369. Divide by zero |

### Bibliography

- [ISO/IEC 9899:1999] Section 6.5.5, Multiplicative Operators
- [Seacord 05] Chapter 5, Integers
- [Warren 02] Chapter 2, Basics

## NUM03-J. Use integer types that can fully represent the possible range of unsigned data

The only unsigned primitive integer type in Java is the 16-bit char data type; all of the other primitive integer types are signed. To interoperate with native languages, such as C or C++, that use unsigned types extensively, any unsigned values must be read and stored into a Java integer type that can fully represent the possible range of the unsigned data. For example, the Java `long` type can be used to represent all possible unsigned 32-bit integer values obtained from native code.

### Noncompliant Code Example

This noncompliant code example uses a generic method for reading integer data without considering the signage of the source. It assumes that the data read is always signed and treats the most significant bit as the sign bit. When the data read is unsigned, the actual sign and magnitude of the values may be misinterpreted.

```
public static int getInteger(DataInputStream is) throws IOException {
    return is.readInt();
}
```

### Compliant Solution

This compliant solution requires that the values read are 32-bit unsigned integers. It reads an unsigned integer value using the readInt() method. The readInt() method assumes signed values and returns a signed int; the return value is converted to a long with sign extension. The code uses an & operation to mask off the upper 32 bits of the long producing a value in the range of a 32-bit unsigned integer, as intended. The mask size should be chosen to match the size of the unsigned integer values being read.

```
public static long getInteger(DataInputStream is) throws IOException {
    return is.readInt() & 0xFFFFFFFFL; // mask with 32 one-bits
}
```

As a general principle, you should always be aware of the signedness of the data you are reading.

### Risk Assessment

Treating unsigned data as though it were signed produces incorrect values and can lead to lost or misinterpreted data.

| Rule | Severity | Likelihood | Remediation Cost | Priority | Level |
|---|---|---|---|---|---|
| NUM03-J | low | unlikely | medium | P2 | L3 |

### Automated Detection

Automated detection is infeasible in the general case.

### Bibliography

- [API 2006] Class DataInputStream, method readInt
- [Harold 1997] Chapter 2, Primitive Data Types, Cross Platform Issues, Unsigned Integers
- [Hitchens 2002] 2.4.5, Accessing Unsigned Data

## NUM04-J. Do not use floating-point numbers if precise computation is required

The Java language provides two primitive floating-point types, float and double, which are associated with the single-precision 32-bit and double-precision 64-bit format values and operations specified by IEEE 754 [IEEE 754]. Each of the floating-point types has a fixed, limited number of mantissa bits. Consequently, it is impossible to precisely represent any
