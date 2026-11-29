# Semantics

1047 The result of the postfix ++ operator is the value of the operand.

# Commentary

That is, the value before the object denoted by the operand is incremented.

# Common Implementations

Having to return the original value as the result, and to update the original value, requires at least one more register, or storage location, than the prefix form.

# Coding Guidelines

An occurrence of the postfix ++ operator may cause the reader to make a cognitive task switch (between evaluating the full expression and evaluating the modification of a storage location). It also requires that two values be temporarily associated with the same object. Having to remember two values requires more memory resources than recalling one. There is also the possibility of interference between the two, closely semantically associated, values (causing one or both of them to be incorrectly recalled). As the previous C sentence discussed, rewriting the code so that a postfix operator is not nested within an expression evaluation may reduce the cognitive resources needed to comprehend that piece of source.

1048 After the result is obtained, the value of the operand is incremented.

# Commentary

That is, at the next sequence point the value of the object will be one larger than it was before the evaluation of this operator (assuming no other value is stored into the object before this sequence point is reached, which would result in undefined behavior).

# C++

> After the result is noted, the value of the object is modified by adding 1 to it, unless the object is of type bool, in which case it is set to true. (Note: this use is deprecated, see annex D. )

The special case for operands of type bool also occurs in C, but a chain of reasoning is required to deduce it.

# Common Implementations

The two values created by the postfix operators (the value before and the value after) are likely to simultaneously require two registers, to hold them. The extent to which the greater call on available processor resources, compared to the corresponding prefix operators, results in less optimal generated machine code will depend on the context in which the operator occurs (i.e., a change to the algorithm to use a different operator may affect the quality of the machine code generated for other operators).

1049 (That is, the value 1 of the appropriate type is added to it.)

# Commentary

If USHRT_MAX has the same value as INT_MAX, then the following increment would have undefined behavior, if the value 1 used has type int. However, it is defined if the value 1 used has type unsigned int (it is assumed that the phrase appropriate type is to be interpreted as a type for which the behavior is defined).

```
```
1 unsigned short u = USHRT_MAX;

3 u++;
```
```