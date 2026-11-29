# 19

# # Special Operators

> > We are all special cases.
> > – Albert Camus

+   - Introduction
+   - Special Operators
+     - Subscripting; Function Call; Dereferencing; Increment and Decrement; Allocation and De-allocation; User-Defined Literals
+   - A String Class
+     - Essential Operations; Access to Characters; Representation; Member Functions; Helper Functions; Using Our String
+   - Friends
+     - Finding Friends; Friends and Members
+   - Advice

# ## 19.1 Introduction

Overloading is not just for arithmetic and logical operations. In fact, operators are crucial in the design of containers (e.g., **vector** and **map**; §4.4), “smart pointers” (e.g., **unique_ptr** and **shared_ptr**; §5.2.1), iterators (§4.5), and other classes concerned with resource management.

# ## 19.2 Special Operators

The operators

```
```
[] () -> ++ -- new delete
```
```

are special only in that the mapping from their use in the code to a programmer’s definition differs slightly from that used for conventional unary and binary operators, such as +, <, and * (§18.2.3). The `[]` (subscript) and `()` (call) operators are among the most useful user-defined operators.