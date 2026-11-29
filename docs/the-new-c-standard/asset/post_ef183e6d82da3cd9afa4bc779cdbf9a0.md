
Each bit that is a value bit shall have the same value as the same bit in the object representation of the corresponding unsigned type (if there are M value bits in the signed type and N in the unsigned type, then M ≤ N).

value bits signed/unsigned

## Commentary

This is a requirement on the implementation. The value bits in the signed integer representation must represent the same power of two as the corresponding bit in the unsigned representation. From this we can deduce that, provided there are no padding bits in the object representation of the unsigned type, the sign bit is the most significant bit.

The relational condition on the number of bits in each value representation is specified in terms of ranges of values elsewhere.

positive 405 signed in signed type is equal to unsigned type

## C90

This requirement is new in C99.

## C++

> > The range of nonnegative values of a signed integer type is a subrange of the corresponding unsigned integer type, and the value representation of each corresponding signed/unsigned type shall be the same.

3.9.1p3

If the value representation is the same, the value bits will match up. What about the requirement on the number of bits?

> > … each of which occupies the same amount of storage and has the same alignment requirements (3.9) as the corresponding signed integer type^40); that is, each signed integer type has the same object representation as its corresponding unsigned integer type.

3.9.1p3

Combining these requirements with the representations listed in 3.9.1p7, we can deduce that C++ has the same restrictions on the relative number of value bits in signed and unsigned types.

## Other Languages

Most languages do not contain both signed and unsigned types. Those languages that do, do not get involved in this level of detail.

## Common Implementations

In most implementations there is one more bit in the value representation of an unsigned type than in its corresponding signed type (the sign bit). The Unisys A Series (see Figure 570.2) is the only processor known to your author where the number of value bits in both the signed and unsigned types are the same.

42) Thus, for example, structure assignment may be implemented element-at-a-time or via memcpy; need not copy any padding bits.

footnote 42

## Commentary

The wording was changed by the response to DR #222, which also contained the following Committee discussion:

### DR #222

> > It was observed that the point of the original footnote was primarily to illustrate one reason why padding bits might not be copied: because member-by-member assignment might be performed. But member-by-member assignment would imply that struct assignment could produce undefined behavior if a member of the struct had a value that was a trap representation. Instead of adding further text explaining that member values that were trap representations were not permitted to render assignment of a containing struct or union object undefined (e.g., if member-by-member copying were used), it was decided that the footnote should simply clarify the issue of padding bits directly.

## C90

The C90 Standard did not explicitly specify that padding bits need not be copied.

## C++

36) By using, for example, the library functions (17.4.1.2) memcpy or memmove. Footnote 36

The C++ Standard does not discuss details of structure object assignment for those constructs that are supported by C. However, it does discuss this issue (12.8p8) for copy constructors, a C++ construct.

## Example

```c
#include <stdio.h>

struct T_1 {
    int mem_1;
    unsigned : 4;            /* Some padding */
    int mem_2: 2;
    double mem_3;
};
struct T_2 {
    int mem_1;
    unsigned int mem_name: 4; /* A named field */
    int mem_2: 2;
    double mem_3;
};
union T_3 {
    struct T_1 su; /* First named member is initialized. */
    struct T_2 sn; /* Both structure types have a common initial sequence. */
} gu;
struct T_1 s;

int main(void)
{
    union T_3 lu;

    lu.su = s;

    if (lu.sn.mem_name != 0)
        printf("Whether this string is output is unspecified\n");
    if (gu.sn.mem_name != 0)
        printf("Whether this string is output is unspecified\n");
}
```

43) It is possible for objects x and y with the same effective type T to have the same value when they are accessed as objects of type T, but to have different values in other contexts. Footnote 43

## Commentary

For this situation to occur, the two objects must contain different bit patterns. But, how can two objects containing different sequences of bits ever be considered to contain the same value?

- When there are padding bits in the object representation. They are padding bits in the sense of not being part of the value representation of the object's effective type. When the object is treated as, for example, an array of unsigned char, the padding bits are included in its value.

- When two different sequences of bits are interpreted using some type to have the same value; for instance, plus and minus zero in signed magnitude or IEC 60559 floating-point. Also, in some implementations, two different sequences of bits can represent the same address in storage.

## C90

This observation was not pointed out in the C90 Standard.

## C++

The C++ Standard does not make a general observation on this issue. However, it does suggest that such behavior might occur as a result of the `reinterpret_cast` operator (5.2.10p3).

## Other Languages

Most languages do not get involved in specifying this level of detail.

## Common Implementations

Very few implementations have padding bits in the object representation of arithmetic types. Most implementations use two's complement notation for integer types. Each value has a unique *value representation* in this notation.

In the past some processors have used 32 bits in the object representation of pointer types, but used fewer bits in their value representation. As the price of memory chips dropped and customers demanded support for greater amounts of storage capacity, vendors upgraded their processors to use the full 32 bits of representation. Processors using 64 bits in their pointer type object representation are now available, but it is expected that it will be some years before memory chip prices reach the point where this capability will be fully utilized. At the time of this writing some processors only use 48 bits effectively making the remaining 16 bits padding.

On segmented architectures, there is often more than one sequence of bits (pointer value representations) capable of denoting the same address.

## Coding Guidelines

This footnote highlights the dangers of developers becoming involved in the representation details of objects.

## Example

```c
1    _Bool negative_zero_may_have_more_than_one_representation(int valu)
2    {
3        if (valu == 0)
4            if (valu & 1) /* Representation used affects the result here. */
5                return 1;
6    return 0;
7    }
```

In particular, if `==` is defined for type *T*, then `x == y` does not imply that `memcmp(&x, &y, sizeof (T)) == 0`.

## Commentary

The equality operators are not defined for operands having structure or union types, so padding bytes are not an issue here. It is also true that

- `x != y` does not imply `memcmp(&x, &y, sizeof(T)) != 0` (this case occurs if both x and y have the same NaN value);
- `(x-y) == 0` does not imply `x == y` (it need not apply for nonzero values of x and y if an implementation does not support subnormals);
- on a segmented architecture, there may be more than one representation of the `null pointer constant; this is discussed elsewhere.`

## Other Languages

Very few languages define a function that is the equivalent of memcmp, so this is rarely an issue. However, some implementations of these languages provide an equivalent function, although such implementations do not usually go into the implications of its use.

## Coding Guidelines

Calling memcmp is making use of representation information, even though developers do not see it in that light. The guideline recommendation dealing with the use of representation information is applicable. Given that C does not contain support for objects having structure or union types as operands of the equality operators, use of memcmp has some attractions. Used in conjunction with the sizeof operator, it does not need modification when new members are added to the types. However, padding bytes do need to be taken into account.

## Commentary

Furthermore, x = y does not necessarily imply that x and y have the same value;

The values -0.0 and +0.0 are different values (dividing by these values results in -∞ and +∞, respectively), but they compare equal. If x and y have different integer types, there are several different cases where they can compare equal and have different values; for instance (assuming the type int is 16 bits and the type long is 32 bits), the values -1 and 0xFFFF compare equal.

For pointer types, equality is defined in terms of them pointing to the same object.

## Other Languages

The values that create this behavior in C are caused by the underlying representations used by the host processor. As such, the cases are applicable to all languages supporting the same C representations that are translated for execution on that processor.

Some languages provide more than one mechanism for comparing for equality. This issue is discussed elsewhere.

## Coding Guidelines

Modern processors have a single representation for integer zero. If the guideline recommendation dealing with comparing objects having floating-point types for equality is followed, there will not be any issues for those types.

## Example

```c
1 #include <stdio.h>

2
3 extern double x, y;
4
5 void f(void)
6 {
7     if (x == y)
8         if ((1.0 / x) != (1.0 / y))
9             printf("x and y are differently signed zeros\n");
10 }

11
12 void g(void)
13 {
14     unsigned int x = 0xffff;
15     signed int y = -1;
16     unsigned long z = 0xffff;
17
18     if (x == y)
19         if ((x == z) != (y == z))
20             printf("int and long probably have the same representation\n");
21     else
```
