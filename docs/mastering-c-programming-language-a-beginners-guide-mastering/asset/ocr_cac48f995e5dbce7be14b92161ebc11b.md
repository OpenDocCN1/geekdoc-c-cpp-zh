```
// Results print
for (auto str : ans) {
    cout << str << " ";
}
return 0;
}
```

# Output:

Hoop Hii

# Higher-Order Functions Provide
the Following Advantages

Many issues may be solved by employing the higher-order
function. For example, create a function that takes a list
and another function as input and applies the second func-
tion to each item of the list before returning the new list.
This may be easily accomplished in Haskell by utilizing the
built-in higher-order function map. The map's definition is
as follows:

# Syntax :

```
map :: (c -> d) -> [c] -> [d]
map _ [ ] = [ ]
map f (y : ys) = f x : map f ys
```

# The Function Initialization Is the First Line

“Is of the type” is represented by the symbol of the element.
[c] represents a list of similar elements written by the
entity after the last -> is always the function’s return type.
In Haskell, a function always returns just one object.