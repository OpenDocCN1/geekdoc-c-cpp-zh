+   - array 325
+   - contiguous
+   - allocated
+   - layout of
+   - objects 1326
+   - structure
+   - layout of
+   - members 1324
+   - later comparison
+   - unary & operator
+   - padding 1144
+   - storage 1326
+   - layout

# Commentary

By definition elements of an array are contiguous and the standard specifies the relative order of members and their possible padding. Some implementations treat objects defined by different declarations in the same way as the declaration of members in a structure definition. For instance, assigning the same relative offsets to objects local to a function definition as they would the equivalent member declarations in a structure type.

The issue of the layout of objects in storage is discussed elsewhere.

This footnote lists all the cases where objects may be adjacent in memory.

# C90

The C90 Standard did not discuss these object layout possibilities.

# C++

The C++ Standard does not make these observations.

# Other Languages

Most languages do not get involved in discussing this level of detail.

# Common Implementations

Most implementations aim to minimize the amount of padding between objects. In many cases objects defined in block scope are adjacent in memory to objects defined textually adjacent to them in the source code.

+   - pointer 360
+   - segmented
+   - architecture
+   - arithmetic 657
+   - standard

If prior invalid pointer operations (such as accesses outside array bounds) produced undefined behavior, subsequent comparisons also produce undefined behavior.

# Commentary

This describes a special case of undefined behavior. (It is called out because, in practice, it is more likely to occur for values having pointer types than values having integer types.) Once undefined behavior has occurred, any subsequent operation can also produce undefined behavior. The standard does not limit the scope of undefined behaviors to operations involving operands that cause the initial occurrence.

# Common Implementations

On many implementations the undefined behavior that occurs when additive operations, on values having an integer type, overflow is symmetrical. That is, an overflow in one direction can be undone by an overflow in the other direction (e.g., INT_MAX+2-2 produces the same result as INT_MAX+2-2). On implementations for processors using a segmented architecture this symmetrical behavior may not occur, for values having pointer types, because of internal details of how pointer arithmetic is handled on segment boundaries.

On some processors additive operations, on integer or pointer types, saturate. In this case the undefined behavior is not symmetrical.

# C90

The C90 Standard did not discuss this particular case of undefined behavior.

# 6.5.11 Bitwise exclusive OR operator

```
exclusive-OR-expression:
AND-expression
exclusive-OR-expression ^ AND-expression
```

# Commentary

The ^ operator can be replaced by a sequence of equivalent bitwise operators; for instance, x ^ y can be written (x & (~y)) | ((~x) & y). However, most processors contain a bitwise exclusive-OR instruction and thus this operator is included in C. Being able to represent a bitwise operator using an equivalent sequence of other operators is not necessarily an argument against that operator being included in C. It is