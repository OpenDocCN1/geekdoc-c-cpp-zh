If all arguments are true, both templates allVar and all will return true at compilation time. AllVar uses variadic templates; all variadic templates are combined with fold expressions. To begin, go to allVar. Variable templates use recursion to evaluate their arguments. As a result, if the parameter pack is empty, the function allVar is the boundary condition. The recursion occurs of the function template allVar. The parameter pack is defined by the three dots. Two operations are supported by parameter packs.

# Output:

```
allVar(true): true
all(true): true
allVar(true, true, false): false
all(true, true, true, false): false
```

# There Are Two Options

Now let's look at the two-fold expression variants that result in four different fold expressions. Fold expression might be difficult to understand at first.

There should be a default value. The binary operator determines this value to be decreased from the right to the left.

Between the algorithms allVar and all, there is a slight difference. For the empty parameter pack, all have the default value true.

In fold expressions, C++17 allows 32 binary operators: "+ - * / % ^ & | = < > >> += -= *= /= %= ^= &= |= <<= >>= == != <= >= && || .* ->*"