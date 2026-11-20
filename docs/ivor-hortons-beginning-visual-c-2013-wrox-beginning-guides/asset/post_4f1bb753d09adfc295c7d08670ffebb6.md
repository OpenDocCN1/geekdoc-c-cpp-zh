
Note that you should *not* use the initializer list form with `auto` because an initializer list has a type. The compiler will not deduce the type from the items in the list, but from the list itself. Suppose you write:

```
auto n {16};
```

The type assigned to `n` will not be `int`, but will be `std::initializer_list<int>`, which is the type of this particular initializer list. You learn more about the `std::initializer_list<>` type later in the book.

You can use the functional form of initialization with `auto`:

```
auto n(16);
```

The variable `n` will be type `int`. Variables defined using the `auto` keyword can be specified as constants:

```
const auto e = 2.71828l; // Type is const long double
```

Of course, you can also use functional notation:

```
const auto dozen(12); // Type is const int
```

The initial value can also be an expression:

```
auto factor(n*pi*pi); // Type is double
```

In this case, the definitions for `n` and `pi` must precede this statement.

When you use `auto`, you are telling the compiler to figure out the type of the variable. The `auto` keyword may seem at this point to be a somewhat trivial feature of C++, but you’ll see later in the book, especially in Chapter 10, that it can save a lot of effort in determining complicated variable types and make your code more elegant. I recommend that you limit the use of `auto` to situations where it has advantages; don’t use it for defining variables of fundamental types.

## DISCOVERING TYPES

The `typeid` operator enables you to discover the type of an expression. To obtain the type of an expression, you simply write `typeid(expression)`. This results in an object of type `type_info` that encapsulates the type of the expression. Let’s look at an example.

Suppose variables `x` and `y` are of type `int` and `double`, respectively. The expression `typeid(x*y)` results in a `type_info` object representing the type of `x*y`, which by now you know to be `double`. Because the result of the `typeid` operator is an object, you can’t write it to the standard output stream just as it is. However, you can output the type of the expression `x*y` like this:

```
cout << "The type of x*y is " << typeid(x*y).name() << endl;
```

This will result in the output:

```
The type of x*y is double
```

You will understand better how this works when you have learned more about classes and functions in Chapter 7. You won’t need to use the `typeid` operator very often but when you do, it is invaluable.

## THE BITWISE OPERATORS

Bitwise operators treat their operands as a series of bits rather than as a numerical value. They work only with integer variables or constants so only types short, int, long, long long, signed char, and char and the unsigned variants of these can be used. The bitwise operators are useful in programming hardware devices, where the status of a device is often represented as a series of individual flags (that is, each bit of a byte signifies the status of some aspect of the device). They also help in situations where you want to pack a set of on-off flags into a single variable. You will see them in action when you look at input/output in detail, where single bits are used to control options for how data is handled.

There are six bitwise operators:

| & bitwise AND | bitwise OR | ^ bitwise exclusive OR |
|---|---|---|
| ~ bitwise NOT | >> shift right | << shift left |

The following sections explain how each of these works.

### The Bitwise AND

The bitwise AND, &, is a binary operator that combines corresponding bits in its operands such that if both corresponding bits are 1, the result is a 1-bit, and if either or both bits are 0, the result is a 0-bit.

The effect of a particular binary operator can be shown in a truth table that shows the results for various combinations of operands. The truth table for & is:

| Bitwise AND | 0 | 1 |
|---|---|---|
| 0 | 0 | 0 |
| 1 | 0 | 1 |

For each row and column combination, the result is the entry at the intersection of the row and column. You can see this in an example:

```
char letter1 { 'A' }, letter2 { 'Z' }, result {};
result = letter1 & letter2;
```

You need to look at the bit patterns to see what happens. The letters 'A' and 'Z' correspond to hexadecimal values 0x41 and 0x5A, respectively. The way in which the bitwise AND operates on these values is shown in Figure 2-7. You can confirm this by looking at how corresponding bits combine in the truth table. After the assignment, result will be 0x40 — the code for the '`' character.

![](img/a15a882028969bf2beb78a417e3d0eec_106_0.png)

Because & produces zero if either bit is zero, you can use this operator to set specific bits in a variable to 0. You achieve this by creating what is called a mask and combining it with the original variable using &. The value of the mask will have a 1 where you want to keep a bit, and 0 where you want to set a bit to zero. The result of AND-ing the mask with a variable will be 0 bits where the mask bit is 0, and 1 bits in the mask correspond to the original bit value where the mask bit is 1. Suppose letter is of type char and you want to zero the high-order 4 bits but keep the low-order 4 bits. This is easily done by combining 0xF0 with letter like this:

```
letter = letter & 0xF0;
```

or, more concisely,

```
letter &= 0x0F;
```

If letter started out as 0x41, it would end up as 0x01 as a result of either of these statements. This operation is shown in Figure 2-8. 0-bits in the mask cause corresponding bits in letter to be set to 0; 1-bits in the mask cause corresponding bits in letter to be kept as they are.

![](img/a15a882028969bf2beb78a417e3d0eec_107_0.png)

Similarly, you can use a mask of 0xF0 to keep the 4 high-order bits and zero the 4 low-order bits. This statement does it:

```
letter &= 0xF0;
```

The value of letter will be changed from 0x41 to 0x40.

### The Bitwise OR

The bitwise OR, |, sometimes called the inclusive OR, combines corresponding bits such that the result is a 1 if either bit is 1, and 0 if both bits are 0. The truth table for the bitwise OR is:

| Bitwise OR | 0 | 1 |
|---|---|---|
| 0 | 0 | 1 |
| 1 | 1 | 1 |

You can exercise this with an example of how you could set individual flags packed into a variable of type int. Suppose style is of type short and contains 16 individual 1-bit flags. Suppose further that you want to set some of the flags to 1. You could define a mask to set the rightmost bit like this:

```
short vdraw (0x01);
```

To set the second-to-rightmost bit, you could define hdraw as:

```
short hdraw (0x02);
```

This statement will set the rightmost two bits in style to 1:

```
style = hdraw | vdraw;
```

This is illustrated in Figure 2-9. Of course, to set the third bit of style to 1, you would use 0x04.

![](img/a15a882028969bf2beb78a417e3d0eec_108_0.png)

Setting particular bits in a word to 1 is a common requirement. You can do this quite easily with a statement such as:

```
style |= hdraw | vdraw;
```

This statement sets the two rightmost bits of `style` to 1 and leaves the other bits in their original state.

### The Bitwise Exclusive OR

The `exclusive OR`, `^`, is so-called because it operates similarly to the inclusive OR but produces 0 when both operand bits are 1. Its truth table is:

| Bitwise XOR | 0 | 1 |
|---|---|---|
| 0 | 0 | 1 |
| 1 | 1 | 0 |

Assuming the same variable values that I used with &, consider this:

```
result = letter1 ^ letter2;
```

This operation XOR-ing these binary values:

```
letter1 0100 0001
letter2 0101 1010
```

This produces:

```
result 0001 1011
```

The variable `result` is set to 0x1B, or 27 in decimal notation.

The `^` operator has another surprising property. Suppose that you have `char` variables, `first` and `last`, with values 'A' and 'z'. Look at these statements:

```
first ^= last;    // Result first is 0001 1011
last ^= first;    // Result last is 0100 0001
first ^= last;    // Result first is 0101 1010
```
