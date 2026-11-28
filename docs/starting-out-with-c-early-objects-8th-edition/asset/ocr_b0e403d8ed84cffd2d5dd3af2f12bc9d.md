Because these fields are only 1 bit in size, we can only put a 1 or a 0 in them. We can expand the capacity of bit fields by making them larger, as in the following example:

```
struct {
    unsigned field1 : 1;
    unsigned field2 : 2;
    unsigned field3 : 3;
    unsigned field4 : 4;
} mybits;
```

Here, mybits.field1 is only 1 bit in size, but others are larger. mybits.field2 occupies 2 bits, mybits.field3 occupies 3 bits, and mybits.field4 occupies 4 bits. Here is a table that shows the maximum values of each field:

| Field Name | Number of Bits | Maximum Value |
|---|---|---|
| mybits.field1 | 1 | 1 |
| mybits.field2 | 2 | 3 |
| mybits.field3 | 3 | 7 |
| mybits.field4 | 4 | 15 |

This data structure uses a total of 10 bits. If you create a bit field structure that uses more bits than will fit in an int, the next int sized area will be used. Suppose we define the following bit field structure on a system that has 16 bit integers.

```
struct {
    unsigned tiny     : 1;
    unsigned small    : 4;
    unsigned big      : 6;
    unsigned bigger   : 8;
    unsigned biggest  : 9;
} flags;
```

The problem that occurs here is that flags.bigger will straddle the boundary between the first and second integer area. The compiler won't allow this to happen. flags.tiny, flags.small, and flags.big will occupy the first integer area, and flags.bigger will reside in the second integer area. There will be 5 unused bits in the first. Likewise, since flags.bigger and flags.biggest cannot fit within one integer area, flags.biggest will reside in a third area. There will be 8 unused bits in the second area, and 7 unused bits in the third.

You can force a field to be aligned with the next integer area by putting an unnamed bit field with a length of 0 before it. Here is an example:

```
struct {
    unsigned first   : 1;
    : 0;
    unsigned second  : 1;
    : 0;
    unsigned third   : 2;
} scattered;
```