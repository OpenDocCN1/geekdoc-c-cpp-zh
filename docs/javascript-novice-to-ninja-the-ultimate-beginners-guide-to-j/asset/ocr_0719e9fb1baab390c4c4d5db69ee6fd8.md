Any value that isn't one of the primitive data types listed above is an object.
These include arrays, functions and object literals, which will be discussed in
later chapters.

JavaScript has a special operator called typeof for finding out the type of a value.

Here are some examples of the different value types:

```
typeof 'hello'
<< 'string'

typeof 10
<< 'number'

typeof true
<< 'boolean'

typeof { ninja: 'turtle' }
<< 'object'

typeof [ 1, 2, 3 ]
<< 'object'
```

An operator applies an operation to a value, which is known as the operand. A
unary operator only requires one operand; for example:

```
typeof 'hello'
```

The operator is typeof and the string 'hello' is the operand.

A binary operator requires two operands; for instance:

```
3 + 5
```

The operator is + and the numbers 3 and 5 are the operands.