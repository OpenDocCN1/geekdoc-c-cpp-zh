This is a fairly complicated example, but it's trivial in comparison to the following expression, which uses the compound assignment operator `&=` to set the bit at position 4 to `0`:

```
bits &= ~(1 << 4)
```

> **Note** The bitwise operators count the positions of bits from right to left, so bit 0 is the rightmost bit, and the bit at position 6 is the bit six places from the right.

Similarly, if you want to set the bit at position 4 to `1`, you can use a bitwise OR `|` operator.

The following complicated expression is based on the compound assignment operator `|=`:

```
bits |= (1 << 4)
```

The trouble with these examples is that although they work, they are fiendishly difficult to understand. They're complicated, and the solution is a very low-level one: it fails to create an abstraction of the problem that it solves.

# # The Same Example Using Indexers

Let's pull back from the preceding low-level solution for a moment and stop to remind ourselves what the problem is. We'd like to use an `int` not as an `int` but as an array of bits. Therefore, the best way to solve this problem is to use an `int` as if it were an array of bits! In other words, what we'd like to be able to write is to access the bit at index 6 of the `bits` variable is something like this:

```
bits[6]
```

And to set the bit at index 4 to `true`, we'd like to be able to write this:

```
bits[4] = true
```

> **Note** To seasoned C developers, the Boolean value `true` is synonymous with the binary value 1, and the Boolean value `false` is synonymous with the binary value 0. Consequently, the expression `bits[4] = true` means 'set bit 4 of the `bits` variable to 1'.

Unfortunately, you can't use the square bracket notation on an `int`—it works only on an array or on a type that behaves like an array. So the solution to the problem is to create a new type that acts like, feels like, and is used like an array of `bool` variables but is implemented by using an `int`. You can achieve this feat by defining an indexer. Let's call this new type `IntBits`. `IntBits` will contain an `int` value (initialized in its constructor), but the idea is that we'll use `IntBits` as an array of `bool` variables.

> **Tip** The `IntBits` type is small and lightweight, so it makes sense to create it as a structure rather than as a class.