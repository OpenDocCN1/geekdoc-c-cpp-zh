# Sample Run:

```
Line 3: isEqual = 1
Line 10: "Hello" is not greater than "There"
Line 15: vecList: 2 3 4 5 1 7 8 9
Line 20: In vecList, the first set of out-of-order elements is: 5 1
Line 21: In vecList, the first out-of-order element is at position 4
```

Table 21-28 describes the logical STL function objects.

# TABLE 21-28 Logical STL Function Objects

| Function object name | Effect |
| :--- | :--- |
| `logical_not<Type>` | Returns `true` if its operand evaluates to `false`; otherwise, it returns `false`. This is a unary function object. |
| `logical_and<Type>` | Returns `true` if both of its operands evaluate to `true`; otherwise, it returns `false`. This is a binary function object. |
| `logical_or<Type>` | Returns `true` if at least one of its operands evaluates to `true`; otherwise, it returns `false`. This is a binary function object. |

# PREDICATES

Predicates are special types of function objects that return Boolean values. There are two types of predicates: unary and binary. Unary predicates check a specific property for a single argument; binary predicates check a specific property for a pair—that is, two arguments. Predicates are typically used to specify searching or sorting criteria. In the STL, a predicate must always return the same result for the same value. Therefore, the functions that modify their internal states cannot be considered predicates.

# Insert Iterator

Consider the following statements:

```
int list[5] = {1, 3, 6, 9, 12}; //Line 1
vector<int> vList; //Line 2
```

The statement in Line 1 declares and initializes list to be an array of five components. The statement in Line 2 declares vList to be a vector. Because no size is specified for vList, no memory space is reserved for the elements of vList. Now suppose that we want to copy the elements of list into vList. Now suppose that we want to copy the elements of list into vList. The statement:

```
copy(list, list + 8, vList.begin());
```