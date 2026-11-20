![](bbox=[0.263, 0.042, 0.735, 0.142])

# Figure 7.9 Shifting bits

Any bits that are moved outside the bits of the integer are thrown away. Also note that when a new space is created, as in Figure 7.9, a 0 is inserted. This method is known as logical shifting.

# UInt8, UInt16, UInt32, Int8, Int16, Int32, and So On

There is a difference between signed and unsigned types. It has nothing to do with autographs. When you have a signed type, it can be positive or negative. The types that start with Int are signed and can be either negative or positive. How does Swift represent a negative value in 8 bits internally? The leftmost bit says whether the number is positive or negative. This is how it is represented internally. A 1 as the first bit means the Int is negative, and a 0 means positive. Any of the types that are Int8, Int16, Int32, and so on) use the first bit to say whether the number is negative or positive. If Int8 has 8 bits available, it now has 7 to represent the number and 1 to represent the sign (see Figure 7.10). UInts (unsigned integers) don’t do this. For example, the max value of UInt8 is 255, and the max value of Int8 is 127. The leftmost bit was worth 128 so 255 – 128 and you are left with 127.

![](bbox=[0.235, 0.525, 0.765, 0.635])

# Figure 7.10 A signed byte: the Int8

In code, however, you can represent –4 in binary like so:

```
var a:Int8 = -0b100
```

# Value Overflow and Underflow

If you try to fit too much into an Int that cannot handle it, you get an error. For example, the max for an Int32 is 2,147,483,647. You don’t have to do math to figure this out. You can figure it out like this:

Click here to view code image

```
Int32.max // 2,147,483,647
Int32.min // -2,147,483,647
Int16.max // 32,767
// etc...
var a:Int32 = 2_147_483_649 // ERROR: integer literal overflows
```