# Bitwise NOT

You use the bitwise NOT operator when you want to invert all the bits. You write the bitwise NOT as a tilde (~). If you invert 0b00001111, you get 0b11110000, which is 240. You can try this out in the playground. You represent the 8 bits as 1 byte by using UInt8. The 8 in UInt8 stands for the number of bits. UInt8 represents 1 byte because it has 8 bits available to store things. This means you have values from 1 to 255 available to you with UInt8. This is the case because if you make all 8 bits set to 1, then 0b11111111 is equal to 255. If you use UInt16, then you have 16 bits available to you, and your max value is much larger, at 65,535. You can try this out in the calculator as we mentioned in the preceding section.

Let's get back to inverting bits, which you could do by first assigning your binary value to a variable and then inverting it. Using bitwise NOT takes everything that was a 1 and makes it a 1 and makes it a 0 and everything that was a 0 and makes it a 1 (see Figure 7.2).

![](bbox=[0.25, 0.34, 0.75, 0.55])

Figure 7.2 Inverting bits with bitwise not

Let's write some code that actually inverts some bits.

Click here to view code image

```
var b:UInt8 = 0b00001111 // 15
~b // 240
```

In this example we created the number 15 represented in bits. We assigned it to a variable that is of type UInt8 so we could store those 8 bits in the perfect container for it. You inverted it with the tilde (~) and you got back 240 because 0b00001111 inverted is 0b11110000 (128 + 64 + 32 + 16 = 240).

# Bitwise AND

Bitwise AND is represented by a single ampersand: &. Whereas bitwise NOT inverts all the bits, bitwise AND changes the bits only if both bits are 1s. For example, say that you have something like what's shown in Figure 7.3.