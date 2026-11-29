# Other Languages

In some languages (e.g., Ada and Algol 68) the identifier used as a loop control variable in a **for** statement is implicitly declared to have the appropriate type (based on the type of the expressions denoting the start and end values).

# Coding Guidelines

The ability to declare identifiers in this context is new in C99 and at the time of this writing there is insufficient experience with its use to know whether any guideline recommendation is worthwhile.

# Semantics

1766 An iteration statement causes a statement called the *loop body* to be executed repeatedly until the controlling expression compares equal to 0.

# Commentary

This defines the term *loop body*. The term *loop* is commonly used as a noun by developers to refer to constructs associated with iteration statements (which are rarely referred to as *iteration statements* by developers). For instance, the terms *loop statement*, or simply a *loop* are commonly used by developers.

Execution of the loop may also terminate because a **break**, **goto**, or **return** statement is executed. The discussion on the evaluation of the controlling expression in an **if** statement is applicable here.

It is often necessary to access a block of storage (e.g., to copy it somewhere else, or to calculate a checksum of its contents). For anything other than the smallest of blocks the overhead of a loop can be significant.

```
void send(register unsigned char *to,
register unsigned char *from,
register int count)
{
do
*to++ = *from++;
while (--count > 0);
}
```

The above loop requires a comparison after ever item copied. Unrolling the loop would reduce the number of comparisons per items copied. However, because count is not known at translation time an optimizer is unlikely to perform loop unrolling. The loop can be unrolled by hand, making sure that code also handles the situation where the number of items being copied is not an exact multiple of the loop unroll factor. A technique proposed by Tom Duff[779] (usually referred to as *Duff's device*) is (the original example used `*to`, i.e., the bytes were copied to some memory mapped serial device):

```
void send(register unsigned char *to,
register unsigned char *from,
int count)
{
register int n = (count+7)/8;

switch (count % 8)
case 0: do { *to++ = *from++;
case 7: *to++ = *from++;
case 6: *to++ = *from++;
case 5: *to++ = *from++;
case 4: *to++ = *from++;
case 3: *to++ = *from++;
case 2: *to++ = *from++;
case 1: *to++ = *from++;
} while (--n > 0);
}
```