# Common Implementations

Many processors have load instructions that convert values having narrower types to a wider type. For instance, loading a byte into a register and either sign extending (signed char), or zero filling (unsigned char) the value to occupy 32 bits (promotion to int). On processors having instructions that operate on values having a type narrower than int more efficiently than type int, optimizers can make use of the as-if rule to improve efficiency. For instance, in some cases an analysis of the behavior of a program may find that operand values and the result value is always representable in their unpromoted type. Implementations need only to act as if the object had been converted to the type int, or unsigned int.

# Coding Guidelines

If the guideline recommendation specifying use of a single integer type is followed there would never be any integer promotions. The issue of implicit conversions versus explicit conversions might be a possible cause of a deviation from this recommendation and is discussed elsewhere.

# Example

```
```c
signed short   s1, s2, s3;
unsigned short us1, us2, us3;

void f(void)
{
    s1 = s2 + s3;  /*
                    * The result of + may be undefined.
                    * The conversion for the = may be undefined.
                    */
    s1 = us2 + s3;  /* The conversion for the = may be undefined. */
    s1 = us2 + s3;  /* The conversion for the = may be undefined. */
                    /*
                     * The result of the binary + is always defined (unless
                     * the type int is only one bit wider than a short; no
                     * known implementations have this property).
                     */
                    /*
                     * Either both shorts promote to a wider type:
                     */
                    s1 = (short)((int)us2 + (int)s3);
                    /*
                     * or they both promote to an unsigned type of the same width:
                     */
                    s1 = (short)((unsigned int)us2 + (unsigned int)s3);
                    */
    s1 = us2 + us3;  /* The conversion for the = may be undefined. */
    us1 = us2 + us3; /* Always defined */
    us1 = us2 + s3;  /* Always defined */
    us1 = s2 + s3;   /* The result of + may undefined. */
}
```
```

Table 675.1: Occurrence of integer promotions (as a percentage of all operands appearing in all expressions). Based on the translated form of this book's benchmark programs.

| Original Type | % | Original Type | % |
| --- | --- | --- | --- |
| unsigned char | 2.3 | char | 1.2 |
| unsigned short | 1.9 | short | 0.5 |