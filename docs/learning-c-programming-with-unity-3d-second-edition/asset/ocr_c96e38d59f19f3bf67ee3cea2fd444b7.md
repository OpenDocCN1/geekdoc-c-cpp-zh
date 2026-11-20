range is either +2^1-(| for holding a 0) or -2^1, which means 2147483647 to -2147483648. Even though computers are limited by the bits per number, we can work with this, so long as we keep these limitations in mind.

# 8.9.3 Bitwise Or |

The bitwise operators |, &, ^, and - are used to manipulate numbers on the bit level rather than on the math level. These are referred to as “Bar” where we assume 1 + 2 = 3. We can also use 1 | 2 = 3, though this is not working in the way you might think it is. The or operator | is used to merge bits together. Looking at the previous 4-bit number, we can use the following notation:

```
1248
1001 = 9
1010 = 5
|
1011 = 13
```

Or in C# we can use the following notation:

```
uint a = 5;    // 1 + 0 + 4 = 5
uint b = 6;    // 0 + 2 + 4 = 6
uint c = a | b; // 1 + 2 + 4 = 7
Debug.Log(c);
```

The above example looks at the 1s, and if either bit is 1, then the resulting bit is set to 1. If both numbers are 1s, then the result is only another 1. Therefore, in the above example, we get the result 7, not 11 as you might imagine.

At first glance, we might not immediately see the advantage of using numbers by the bits that they are made of. However, programmers like to think in strange ways, and to learn how to write code is to think like a programmer, which is never an easy task.

# 8.9.4 Enums and Numbers

If we use an enum, we can set each value to a number.

```
enum CharacterClasses
{
    Farmer = 0x00,
    Fighter = 0x01,
    Thief = 0x02,
    Wizard = 0x04,
    Archer = 0x08
}
```

If we use the above enum, you can see some assignments to number values. You should also notice that they are being assigned the same values that are used when counting in binary. Therefore, if 0000 is a farmer, then 0001 is a fighter. This means 0010 is a thief, 0100 is a wizard, and 1000 is the archer. What should happen if we want to have a multiclass character who is a fighter wizard?