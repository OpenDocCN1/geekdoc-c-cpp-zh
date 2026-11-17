Each integer data type in C is either *signed* or *unsigned*. A signed type can hold a range of positive and negative numbers, with zero near the middle of the range. An unsigned type can hold only nonnegative numbers; its range starts with zero and runs up.

The most basic integer types are *int*, which normally can hold numbers from -2,147,483,648 to 2,147,483,647, and **unsigned int**, which normally can hold numbers from 0 to 4,294,967,295. (This assumes *int* is 32 bits wide, always true for GNU C on real computers but not always on embedded controllers.) See Section 11.1 [Integer Types], page 46, for full information about integer types.

When a basic arithmetic operation is given two signed operands, it does signed arithmetic. Given two unsigned operands, it does unsigned arithmetic.

If one operand is *unsigned int* and the other is *int*, the operator treats them both as unsigned. More generally, the common type of the operands determines whether the operation is signed or not. See Section 24.5 [Common Type], page 156.

Printing the results of unsigned arithmetic with *printf* using '%d' can produce surprising results for values far away from zero. Even though the rules above say that the computation was done with unsigned arithmetic, the printed result may appear to be signed!

The explanation is that the bit pattern resulting from addition, subtraction or multiplication is actually the same for signed and unsigned operations. The difference is only in the data type of the result, which affects the *interpretation* of the result bit pattern, and whether the arithmetic operation can overflow (see the next section).

But '%d' doesn't know its argument's data type. It sees only the value's bit pattern, and it is defined to interpret that as *signed int*. To print it as unsigned requires using '%u' instead of '%d'. See Section “Formatted Output” in *The GNU C Library Reference Manual*.

Arithmetic in C never operates directly on narrow integer types (those with fewer bits than *int*; Section 11.1.3 [Narrow Integers], page 47). Instead it “promotes” them to *int*. See Section 24.4 [Operand Promotions], page 156.

# ## 6.3 Integer Overflow

When the mathematical value of an arithmetic operation doesn't fit in the range of the data type in use, that's called *overflow*. When it happens in integer arithmetic, it is *integer overflow*.

Integer overflow happens only in arithmetic operations. Type conversion operations, by definition, do not cause overflow, not even when the result can't fit in its new type. See Section 11.1.4 [Integer Conversion], page 47.

Signed integers use two's complement representation, in which the most negative number lacks a positive counterpart (see Chapter 27 [Integers in Depth], page 190). Thus, the unary ‘-’ operator on a signed integer can overflow.

# ### 6.3.1 Overflow with Unsigned Integers

Unsigned arithmetic in C ignores overflow; it produces the true result modulo the *n*th power of 2, where *n* is the number of bits in the data type. We say it “truncates” the true result to the lowest *n* bits.

A true result that is negative, when taken modulo the *n*th power of 2, yields a positive number. For instance,