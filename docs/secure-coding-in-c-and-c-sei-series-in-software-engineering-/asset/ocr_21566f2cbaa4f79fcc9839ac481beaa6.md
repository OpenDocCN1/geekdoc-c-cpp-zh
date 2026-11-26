to the type and the representation.

In C, each unsigned integer type, excluding the type `_Bool`, has a corresponding signed integer type that occupies the same amount of storage.

_Standard signed integer types_ include the following types, in nondecreasing length order (for example, `long long int` cannot be shorter than `long int`):

+   1. signed char
+   2. short int
+   3. int
+   4. long int
+   5. long long int

Except for `char`, `signed` can be omitted (unadorned `char` acts like either `unsigned char` or `signed char`, depending on the implementation and, for historical reasons, is considered a separate type). `int` can be omitted unless it is the only keyword present.

Furthermore, all sufficiently small nonnegative values have the same representation in corresponding signed and unsigned types. One bit, which is called the sign bit and is treated as the highest-order bit, indicates whether the represented value is negative. The C Standard permits negative values to be represented as sign and magnitude, one's complement, or two's complement.

# Sign and Magnitude

The sign bit represents whether the value is negative (sign bit set to 1) or positive (bit set to 0), and the other value (nonsigning) bits represent the magnitude of the value in pure binary notation (same as for unsigned). To negate a sign and magnitude value, just toggle the sign bit.

For example, `0000101011` equals 43 in pure binary notation or sign and magnitude. To negate this value, simply set the sign bit: `1000101011` = -43.

# One's Complement

In one's complement representation, the sign bit is given the weight -(2<sup>N-1</sup> - 1), and the other value bits have the same weights as for unsigned. For example, `1111010100` equals -43 in one's complement representation. Given a width of 10 bits, the sign bit is given the weight -(2<sup>9</sup> - 1) or -511. The remaining bits equal 468, so 468 - 511 = -43.

To negate a one's complement value, toggle each bit (including the sign bit).

# Two's Complement

In two's complement representation, the sign bit is given the weight -(2<sup>N-1</sup>), and the other value bits have the same weights as for unsigned. For example, `1111010101` equals -43 in two's complement representation. Given a width of 10 bits, the sign bit is given the weight -(2<sup>9</sup>) or -512. The remaining bits equal 469, so 469 - 512 = -43.

# One's Complement Arithmetic

The one's complement representation of integers replaced sign and magnitude representation because the circuitry was easier to implement. Many early computers, including those manufactured by Digital, CDC, and UNIVAC, used one's complement representation of integers.

A one's complement representation of a negative integer value is formed by writing the pure binary representation of the positive value and then reversing each bit. (Each 1 is replaced with a 0, and each 0 is replaced with a 1. Even the sign bit is reversed.)

Adding a pair of one's complement integers involves two steps:

+   1. Perform a binary addition of the pair of one's complement integers.
+   2. If a 1 is carried past the most significant bit, add it into the least significant bit of the sum.

# One's Complement Addition