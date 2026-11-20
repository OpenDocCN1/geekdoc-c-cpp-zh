```
int hexMax = 0x7fffffff;
Debug.Log("max in hex:" + hexMax);
// max in hex:2147483647
```

```
int intMax = int.MaxValue;
Debug.Log("max from int:" + intMax);
// max from int:2147483647
```

The int is 8 nibbles long. Or rather 8 hexadecimal digits long. The max value of which is 0x7fffffff. The max value is also stored in the int.MaxValue accessor. Smaller values, like 0xff will fit into an int, so assignments using fewer hex digits are perfectly valid.

# 8.11.1 Two's Complement Unary Operator ~

The unary operator ~ referred to as a tilde works on int values, and if you use byte b = 0 x 01;, then ~b; C# will automatically up-cast the byte to an int before performing the operation. In general, the int type is the more universal of the different integer numbers used in C#. It's just 8 nibbles long, or 4 bytes. Aside from the casting implications of using the ~ operator, this operator does an interesting trick. If we have 0001, the ~ operator applied to this nibble gives us 1110. This two's complement is used for many different things, including addition.

To change an int from 10 to -10 using binary operations, we use a method known as two's complement. If we wanted to use multiplication, we could go that route; however, by using a bitwise operation, we can speed up the process. Starting with a value, say an int -1 that would look like binary 32 1s.

```
int negOne = -1;
ShowBits(negOne);
// bits in int:-1
// 11111111111111111111111111111111
```

With a slightly more interesting number like 10 which in hex is 0x0a have 0101 followed by a bunch of 0s.

```
int ten = 0x0a;
ShowBits(ten);
// bits in int:10
// 01010000000000000000000000000000
```

We can use the complement bitwise operator ~ to flip the bits. Therefore, if we look at the important value after ~ we see the following:

```
int nTen = ~ten;
ShowBits(nTen);
// bits in int:-11
// 10101111111111111111111111111111
```

Therefore, to get the correct value, add 1 to ~n and assign that to p.

```
int nTenOne = ~ten + 1;
ShowBits(nTenOne);
// bits in int:-10
// 01101111111111111111111111111111
```