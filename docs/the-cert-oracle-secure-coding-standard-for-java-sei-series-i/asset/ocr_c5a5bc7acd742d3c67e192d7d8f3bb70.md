# Compliant Solution

This compliant solution requires that the values read are 32-bit unsigned integers. It reads an unsigned integer value using the readInt() method. The readInt() method assumes signed values and returns a signed int; the return value is converted to a long with sign extension. The code uses an & operation to mask off the upper 32 bits of the long producing a value in the range of a 32-bit unsigned integer, as intended. The mask size should be chosen to match the size of the unsigned integer values being read.

```
public static long getInteger(DataInputStream is) throws IOException {
    return is.readInt() & 0xFFFFFFFFL; // mask with 32 one-bits
}
```

As a general principle, you should always be aware of the signedness of the data you are reading.

# Risk Assessment

Treating unsigned data as though it were signed produces incorrect values and can lead to lost or misinterpreted data.

| Rule | Severity | Likelihood | Remediation Cost | Priority | Level |
|---|---|---|---|---|---|
| NUM03-J | low | unlikely | medium | P2 | L3 |

Automated Detection Automated detection is infeasible in the general case.

# Bibliography

+   [API 2006] Class DataInputStream, method readInt
+   [Harold 1997] Chapter 2, Primitive Data Types, Cross Platform Issues, Unsigned Integers
+   [Hitchens 2002] 2.4.5, Accessing Unsigned Data

# NUM04-J. Do not use floating-point numbers if precise computation is required

The Java language provides two primitive floating-point types, float and double, which are associated with the single-precision 32-bit and double-precision 64-bit format values and operations specified by IEEE 754 [IEEE 754]. Each of the floating-point types has a fixed, limited number of mantissa bits. Consequently, it is impossible to precisely represent any