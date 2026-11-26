working with binary variables. We discuss this aspect further throughout the following pages. With a multiplication, this same approach cannot be applied in such a direct and optimized way.

Two other very important operators are the left and right shift operators, respectively. The left shift operator is indicated with `<<` while the right shift operator is indicated with `>>`. The left shift operator is a binary operator applied as follows:

```
c = a << b;
```

It shifts the bits of the variable `a`, `b` bits to the left, filling the word on the right with bits of value 0. The bits leaving the word on the left are discarded.

For example, `1 << 2 = 4`. The reason for this is simple. The constant 1 only has the rightmost bit equal to 1, while all others are 0. Instead, for variables of the `unsigned char` type, we have, for example, `3 << 7 = 128`, given that the first 1 on the left is eliminated. If we consider a `char` of eight bit, we have 00000001. Shifting all of them two positions to the left, we get 00000100, i.e., the value of 4 in base ten. Clearly, a left shift operation by `b` bits is equivalent to a multiplication by a factor `2^b` until none of the bits equal to 1 reach the end of the word.

The right shift operator is applied as follows:

```
c = a >> n;
```

It shifts the bits of the word `a`, `n` places to the right. The lower bits on the right are eliminated. In the case of an `unsigned` variable, bits with value 0 are inserted on the left. In section 14.2 we give some more information on what happens on the leftmost bits of a word for variables with a sign. For now, though, (we do not make any general assumption on their value. For example, (assuming zeros are inserted on the left) `21 >> 3 = 2` because 21 equals `16 + 4 + 1` and, thus, in binary equals `10101`. Moving these three bits to the right, we get 10 in binary which is precisely 2 in decimal.

Finally, we introduce the bitwise NOT operator: `~`. This operator transforms each bit of the variable to which it is applied in its one complement. It is used as follows

```
b = ~a;
```

For example, in binary notation, the NOT of an `unsigned char` variable 4 is, `00000100 = 11111011` equal to 251 in decimal.