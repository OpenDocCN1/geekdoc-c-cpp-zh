```
byte aNumber = 32;
```

The 32 is an int literal, but the compiler is smart enough to see that you are trying to store it in a byte and can ensure by inspection that 32 is within the allowed range for a byte. The compiler handles it. In contrast, if you used a literal that was too big for a byte, you would get a compiler error, preventing you from compiling and running your program.

This same rule also applies to sbyte, short, and ushort.

If your literal value is too big to be an int, it will automatically become a uint literal, a long literal, or a ulong literal (the first of those capable of representing the number you typed). You will get a compiler error if you make a literal whose value is too big for everything. To illustrate how these bigger literal types work, consider this code:

```
long aVeryBigNumber = 10000000000; // 10 billion would be a `long' literal.
```

You may occasionally find that you want to force a smaller number to be one of the larger literal types. You can force this by putting a U or L (or both) at the end of the literal value:

```
ulong aVeryBigNumber = 10000000000U;
aVeryBigNumber = 10000000000L;
aVeryBigNumber = 10000000000UL;
```

U signifies that it is unsigned and must be either a uint or a ulong. L indicates that the literal must be a long or a ulong, depending on the size. A UL indicates that it must be a ulong. These suffixes can be uppercase or lowercase and in either order. However, avoid using a lowercase l because it looks too much like a 1.

You shouldn’t need these suffixes very often.

# The Digit Separator

When humans write a long number like 1,000,000,000, we often use a separator like a comma to make interpreting the number easier. While we can’t use the comma for that in C#, there is an alternative: the underscore character (_).

```
int bigNumber = 1_000_000_000;
```

The normal convention for writing numbers is to group them by threes (thousands, millions, billions, etc.), but the C# compiler does not care where these appear in the middle of numbers. If a different grouping makes more logical sense, use it that way. All the following are allowed:

```
int a = 123_456_789;
int b = 12_34_56_78_9;
int c = 1_2_3_4_5;
```

# Choosing Between the Integer Types

With eight types for storing integers, how do you decide which one to use?

On the one hand, you could carefully consider the possible range of values you might want for any variable and then pick the smallest (to save on memory usage) that can fit the intended range. For example, if you need a player’s score and know it can never be negative, you have cut out half of the eight options right there. If the player’s score may be in the hundreds of thousands in any playthrough, you can rule out byte and ushort because they’re not big enough. That leaves you with only uint and ulong. If you think a player’s score might