![](bbox=[0.19, 0.03, 0.81, 0.22])

Figure 7.5 Performing a bitwise OR on two bytes with the result in the middle

When you use the bitwise OR operator, the result is all 1s (255). You can try this out with code like so:

```
Click here to view code image
var a:UInt8 = 0b11111010 //250
var b:UInt8 = 0b01010111 //87
a|b //255
```

Figure 7.6 shows another example in which both inputs are 0, so the resulting bit is 0 also.

![](bbox=[0.19, 0.4, 0.81, 0.57])

Figure 7.6 Another bitwise OR comparing two bytes

You could write this comparison as follows:

```
Click here to view code image
var a:UInt8 = 0b11010010 //210
var b:UInt8 = 0b01010110 //86
a|b //214
```

# Bitwise XOR

Otherwise known as the exclusive OR operator, written as ^, bitwise XOR compares two inputs and returns 1 when the two inputs are different (see Figure 7.7).