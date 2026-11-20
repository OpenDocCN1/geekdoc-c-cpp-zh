If we subtract 1 from -0x80, we get a 127 printed to the Unity's Console panel, not -129. Again, we roll numbers even though we're using a different notation. The difference in notation hasn't changed the nature of how the data is stored or calculated.

# 8.10.1 Two's Complement

To change an int from 10 to -10 using binary operations, we use a method known as two's complement. If we wanted to use multiplication, we could go that route; however, by using a bitwise operation, we can speed up the process. Starting with a value, say an int -1 that would look like binary 1111 1111 or

```
int n = -0x01;
```

We can use the complement bitwise operator ~ to flip the bits. Therefore, if we look at the important bits, we'll have 0000 0000, which turns into decimal 0.

```
int n = -0x10;
int p = -n;
Debug.Log("before: " + n + " after: " + p);
```

The code fragment produces the following output:

before: -1 after: 0

Therefore, to get the correct value, add 1 to -n and assign that to p.

```
int n = -0x10;
int p = -n+1;
Debug.Log("before: " + n + " after: " + p);
```

This prints out the following:

before: -1 after: 1

And we get the same as if we had used int p = -n; on the value. So why do things this way? In short, bitwise operations are faster. When performance becomes an issue, bitwise operations are the closest thing we can use in C# to talk to the computer's hardware. In a way, we're using the native instructions that the CPU already uses. Because of this near one-to-one translation from your code to computer instructions, bitwise operations can be faster in some situations.

# 8.10.2 Unary Operator ~

The unary operator ~ works on int values, and if you use byte b = 0x01;, then ~b; C# will automatically upcast the byte to an int before performing the operation. In general, the int is the more universal of the different integer numbers used in C#.

Aside from the casting implications of using the ~ operator, this operator does an interesting trick. If we have 0001, the ~ operator applied to this nibble gives us 1110. This two's complement is used for many different things, including addition.

# 8.10.3 Bitwise Addition and Subtraction

The computer's CPU actually has no + and - circuits built into it. It's actually a collection of these bitwise operators. Because of this reason, it's an interesting exercise to understand what it's actually doing when you do something simple like 7 + 3.