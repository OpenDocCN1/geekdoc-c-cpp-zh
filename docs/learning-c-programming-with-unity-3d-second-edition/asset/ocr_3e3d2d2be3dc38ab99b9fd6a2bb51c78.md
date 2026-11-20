communicate with a serial bus, a computer interface to send bytes between systems. This dictated that the lower values needed to be calculated first. Today most modern CPUs are big endian since, as humans, we read the largest values first, not last. A million one hundred eleven thousand one hundred and eleven begins with the large value and works down to the smallest value. Modern assembly is organized in the same way.

# 8.9.2 Signed or Unsigned

The same system as above works for a byte that is eight 1s and 0s. An int stores 32 1s and 0s, but there’s a catch. The words signed and unsigned indicate if a number is allowed to have negative values. If the number is signed, then you lose a bit to indicate a plus + or minus – sign; though you don’t usually see a plus + symbol in front of a positive number, it is inferred.

To go back to our 2-bit number, we’d only be able to count to three values again. To begin we can start with 10 what would translate into –1. When the first bit represents a value, the second bit indicates a sign. We can use 00 to indicate a 0 and 11 to indicate a +1. We still have three usable values: -1, 0, and +1. Whether or not a bit is used to indicate a plus or minus – sign is called signed or unsigned. When we have only positive values, we consider that an unsigned number; if we can show both positive and negative numbers, programmers call this signed.

```
sbyte sbite = (sbyte)-127;
ShowBits(sbite);
// bits in -127:
// 10000001
```

A signed byte or sbyte is a number from -127 to +127. Using little endian bits, the last bit is 1 if the value is negative and 0 if the value is positive. In the case with -1 we get a lot of 1s. The reason for this is that with negative numbers we change how we use the value of the bits. The system is more like, what value do you subtract from 128 to reach the value in the signed byte?

```
ShowBits((sbyte)-1);
// bits in -1:
// 11111111
```

```
ShowBits((sbyte)1);
// bits in 1:
// 10000000
```

```
ShowBits((sbyte) 0);
// bits in 0:
// 00000000
```

```
ShowBits((sbyte)127);
// bits in -127:
// 10000000
```

```
ShowBits((sbyte)-127);
// bits in -127:
// 10000001
```