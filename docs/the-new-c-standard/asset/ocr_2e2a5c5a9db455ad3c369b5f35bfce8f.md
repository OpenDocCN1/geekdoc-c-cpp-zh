# Common Implementations

Early implementations of C evaluated all floating-point expressions in double-precision. This practice has continued in some implementations because developers have become used to the extra precision in calculations (also some existing code relies on it).

Processor designers have taken a number of different approaches to the architecture of hardware floating-point units.

+   Extended based. Here all floating-point operands are evaluated in an extended format. For instance, the Intel x86 operates on an 80-bit extended floating-point format. Other processors whose arithmetic engine operates on an extended format include the Motorola 68888 and Intel 960.

+   Double based. Here floating-point operands are evaluated in the double format. Processors whose arithmetic engine operates on double format include IBM RS/6000 and Cray (which has no IEC 60559 single format at all).

+   Single/double based. Here the processor instructions operate on floating-point values according to their type. Operations on the single format are often faster than those on double. Processors whose arithmetic engine operates like this include MIPS, SUN SPARC, and HP PA-RISC.

+   Single/double/extended based. Here the processor provides instructions that can operate on three different floating-point types. Processors whose arithmetic engine operates like this include the IBM/370.

# Coding Guidelines

The existence of evaluation formats are a cause for concern (i.e., they are a potential cost). Porting a program, which uses floating-point types, to an implementation that is identical except for a difference in FLT_EVAL_METHOD can result in considerably different output.

Many floating-point expressions are exact, or correctly rounded, when evaluated using twice the number of digits of precision as the data. For instance:

```
float cross_product(float w, float x, float y, float z)
{
return w * x - y * z;
}
```

yields a correctly rounded result if the expression is evaluated to the range and precision of type double (and the type double has at least twice the precision of the type float). By a happy coincidence, the developer may have obtained the most accurate result. Writing code that has less dependence of happy coincidences requires more effort:

```
float cross_product(float w, float x, float y, float z)
{
return ((double)w) * x - ((double)y) * z;
}
```

These coding guidelines are not intended as an introductory course on the theory and practicalities of coding floating-point expressions. But, it is hoped that readers will be sufficiently worried by the issues pointed out to either not use floating-point types in their programs or to become properly trained in the subject.

# Example

```
#include <tgmath.h>

static float glob;
```