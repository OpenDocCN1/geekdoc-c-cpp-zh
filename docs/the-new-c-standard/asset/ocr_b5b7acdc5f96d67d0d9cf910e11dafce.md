# 5.1.2.3 Program execution

*Inexact* occurs if the rounded result of an operation is not identical to the exact (infinitely precise) result. This happens when the result of an operation overflows, or underflows, or is not exactly representable in the precision used. For instance, when FLT_RADIX == 2, the value of 1.0/10.0 is inexact, but is exact when FLT_RADIX == 10 (in the past, computers sold into the business market, where division by powers of 10 is common, were often designed to use a base 10-radix for this reason). One use for this flag is to support integer arithmetic in a floating-point unit.

*Underflow*: the result of an arithmetic operation, needs to be represented as a subnormal number or between zero and the smallest subnormal number. Underflow can also cause an exception to be raised.[308]

*Overflow*: the result of an arithmetic operation, is greater than the largest finite floating-point number. For, divide-by-zero, as the name suggests, an attempt has been made to divide by zero (except for the special case where the numerator is also zero). It also occurs if an operation on a finite value yields an exact infinite result. Invalid operation—this might include subtracting infinity from infinity, or dividing infinity by infinity, or zero by zero.

> The following modes shall be implemented:
> 
> 1. rounding, to control the direction of rounding errors,
> 2. and in certain implementations, rounding precision, to shorten the precision of the result.
> 
> *[This is not required for chips that do: single = single OP single. It is required for chips that do everything in more precision than single, such as Intel x87].*
> 
> 3. The implementation may, at his option, implement the following modes: traps disabled/enabled, to handle exceptions.

**Warning:** The IEC 559 Standard copied the preceding words from the IEEE-754 and IEEE-854 standards incorrectly, changing the meaning. Make sure you have a copy of the IEC 60559 document, not IEC 559.

# C90

The dependence on this floating-point format is new in C99. But, it is still not required.

# C++

The C++ Standard does not make these observations about IEC 60559.

# Common Implementations

Most processors implement the status flags listed here. The function _control87 was supported by many MS-DOS based (with continuing compatibility support under Windows) implementations hosted on Intel x86 processors. This function enabled various Intel x87 maths coprocessor (now integrated with the CPU) control flags to be read and set.

Most implementations assume that the developer will not change the control modes (such usage is rare and handling it can introduce a large performance penalty) and that the processor will be running in round-to-nearest and default precision. If the user changes either mode and then calls a library function, defined in the headers <cmath.h> or <stdio.h>, incorrect results could be returned. The better vendors may supply two versions of the library: one that assumes the floating-point environment is the default one, and a slower one that allows for the developer altering the environment.

# Coding Guidelines

The setting of the status flags and control modes defined in IEC 60559 represents information about the past and future execution of a program. Floating-point operations are a technically complex subject and the extent to which developers or source code alter or test this information will depend on many factors. Apart from the general exhortation to developers to be careful and to make sure they know what they are doing, there is little of practical use that can be recommended.