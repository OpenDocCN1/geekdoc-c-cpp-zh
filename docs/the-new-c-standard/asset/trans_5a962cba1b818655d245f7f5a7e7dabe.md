

or with overflow wrapping silently to produce the correct result, the actual execution need only produce the same result, possibly omitting the promotions.

## Commentary

Silently wrapping to produce the correct result is the most commonly seen processor behavior. Because c1 and c2 have the same types in this example, there are no potential complications introduced by them having different signed types.

## Common Implementations

Modern processor instructions invariably operate on the contents of registers. These having been zero filled or sign extended, if necessary, when the value was loaded from storage, irrespective of the size of the value loaded. The cast, for promoted values, is thus implicit in the load instruction.

Older processors (including the Intel x86 processor family) have the ability to load values into particular bytes of a register. It is possible for some instructions to operate on these subparts of a register. The original rationale of such a design is that instructions operating on smaller ranges of values could be made to execute faster than those operating on larger ranges. Technology has now advanced (the Intel x86 in particular) to the stage where there are no longer any performance advantages to such a design. The issue is now one of economics— wider processor buses incur higher costs.

Some implementations (e.g., Tasking[22]) support an option that causes operations on operands having character type to be performed using processor instructions that manipulate 8-bit values (i.e., the integer promotions are not performed).

## Coding Guidelines

In expressions such as:

```c
unsigned char c1, c2, c3;

void f(void)
{
    if (c1 == c2 + c3)
        c1 = 3;
}
```

there is a commonly encountered incorrect assumption made by developers that in this case the equality and arithmetic operations are all performed at character type, the result of the addition always being kept within range of the type unsigned char. Recommending that all developers be trained on the default integer promotions and the usual arithmetic conversions is outside the scope of these coding guidelines. These coding guidelines are not intended to recommend against the use of constructs that are obviously faults (perhaps resulting from poor training).

## EXAMPLE 3

Similarly, in the fragment

```c
float f1, f2;
double d;
/* ... */
f1 = f2 = d;
```

the multiplication may be executed using single-precision arithmetic if the implementation can ascertain that the result would be the same as if it were executed using double-precision arithmetic (for example, if d were replaced by the constant 2.0, which has type double).

## Commentary

Such ascertaining is very hard, in practice, to do for floating-point arithmetic. It is also very tempting (instructions that operate on single-precision values are sometimes much faster than those that operate on double-precision values; not on Intel x87 where operations on objects having type long double are fastest).

The precision in which floating-point operations take place is not just a matter of performance. A numerical algorithm may depend on a particular level of accuracy. More-than-expected accuracy can sometimes be just as damaging to the final result as less-than-expected accuracy.

## EXAMPLE 4

Implementations employing wide registers have to take care to honor appropriate semantics. Values are independent of whether they are represented in a register or in memory. For example, an implicit spilling of a register is not permitted to alter the value. Also, an explicit store and load is required to round to the precision of the storage type. In particular, casts and assignments are required to perform their specified conversion. For the fragment

```c
double d1, d2;
float f;
d1 = f = expression;
d2 = (float) expression;
```

the values assigned to d1 and d2 are required to have been converted to float.

### Commentary

register spilling

Spilling is a technical code-generation term for what happens when the generator runs out of free working registers. It has to temporarily copy the contents of a register to a holding area in storage, freeing that register to be used to hold another value. Compiler writers hate register spills (not being able to generate code that only requires the available registers is seen as a weakness in the quality of their product).

There may not need to be an explicit store-and-load operation to round a value to the precision of the storage type. A processor instruction may be available to perform such as a conversion, which has the same effect. Even if they are converted back to the type double prior to the assignment, the sequence of cast operations (double) (float) is not a no-operation. The conversion to type float may result in a loss of precision in the value converted.

### C90

This example is new in C99.

### Common Implementations

The floating-point unit for the Intel x86 processor family[637] uses 80 bits internally to represent floating-point values. All floating-point operations are usually performed using this representation. A precision-control word allows this behavior to be changed during program execution for the floating add, subtract, multiply, divide, and square root instructions. However, this control word only affects the precision of the significand; the range of possible exponent values is not reduced (15 bits are always used). Because the range of exponent values is not reduced, it is possible to represent smaller values than would be possible in the single- or double-precision type. The only way to ensure that all additional bits used in the 80-bit representation are removed is to store the value, to storage, and reload it. The specification of the Java virtual machine requires that floating-point operations be carried out to the accuracy of the type, only. Performing the store/load operations needed to meet this requirement causes a factor of 10 performance penalty, although techniques to reduce this to a factor of 2 to 4 have been proposed.[676]

Some implementations (e.g., Microsoft Visual C++, gcc) provide an option that results in all reads of objects (having a real type) to be loaded from the object (all assignments also cause the object value to be updated). By not optimizing the generated machine code to reuse any value that happens to be in one of the floating-point registers, the consistency of expression evaluations is improved. If this option is not enabled, there is the possibility that a reference to an object will have greater precision in some cases because the value used was one already present in an 80-bit register, with potentially greater accuracy because it had been returned as the result of an arithmetic operation, and not loaded from storage.

A register spill has the potential for altering the value of a floating-point number. For instance, if registers hold values to greater precision than the representation of a subexpression's C type, the instructions used to perform the spill may choose to save the exact register contents to temporary storage or may round the result to the C type. On some processors the overhead of storing the exact register contents is much higher than using the ordinary floating store instructions; some implementations have been known to choose to use the faster instructions, effectively rounding an intermediate result in those cases where a register spill had to be made.

### Example

In the following:

```c
#include <stdio.h>

double f3, f1, f2;

void f(void)
{
    f3=f1+f2; /* The assignment. */

    if (f3 == (f1+f2)) { /* A simple comparison. */
        printf("As expected\n");
    } else
        printf("Did not expect to get here (but it can happen)\n");
    if (f3 == (double)(f1+f2)) /* Another comparison. */
        printf("As expected\n");
    } else
        printf("This never appears\n");
}
```

the assignment will scrape off any extra bits that may be held by the processor performing the addition. In the simple comparison it would be tempting (and permitted by the standard) for an implementation, in terms of quality of generated machine code, to perform the addition of f1 and f2, hold the result in a register, and then compare against f3. However, if the result of the addition is not adjusted to contain the same number of representation bits as were stored into f3, there is the possibility that any extra bits returned by the addition operation will cause another comparison to fail.

> 210 EXAMPLE 5 Rearrangement for floating-point expressions is often restricted because of limitations in precision as well as range. The implementation cannot generally apply the mathematical associative rules for addition or multiplication, nor the distributive rule, because of roundoff error, even in the absence of overflow and underflow. Likewise, implementations cannot generally replace decimal constants in order to rearrange expressions. In the following fragment, rearrangements suggested by mathematical rules for real numbers are often not valid (see F.8).

```c
double x, y, z;
/* ... */
x = (x + y) * z;  /* not equivalent to x += y * z; */
z = (x - y) + y;  /* not equivalent to z = x; */
z = x + x + y;    /* not equivalent to z = x + (1.0 + y); */
y = x / 5.0;      /* not equivalent to y = x * 0.2; */
```

### Commentary

The normal arithmetic identities that hold for unsigned integer types (and sometimes for signed integer types) rarely hold for floating-point types.

### C90

This example is new in C99.

### Other Languages

Fortran is known for its sophistication in handling floating-point calculations.

### Common Implementations

The average application does not use floating-point types. Applications involving intensive floating-point calculations tend to be niche markets, and there are niche vendors who specialize in translating programs that perform lots of floating-point operations.

