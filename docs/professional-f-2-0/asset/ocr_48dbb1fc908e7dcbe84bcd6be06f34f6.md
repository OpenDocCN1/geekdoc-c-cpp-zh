Consider this function which simply returns the minimum of two arguments:

```
> let min arg1 arg2 = if arg1 < arg2 then arg1 else arg2;;
```

```
val min : 'a -> 'a -> 'a when 'a : comparison
```

Here the type inference engine saw that arg1 and arg2 were compared with the less-than operator inside of the min function and so inferred that the arguments to min must have the same restrictions as the arguments to less-than. That is, they both must be the same type and have the comparison constraint. The less-than operator could just as well be another function. In that case the argument types would be inferred based on the signature of that other function.

There are a few important caveats to this. The first is that numerical operators are resolved to int if not observed being used in another context. For example, if you define a simple add function without any context you might expect it to generalize to all of the potential inputs of the plus operator. This is not the case; instead it will take and return integers by default.

```
> let add a b = a + b;;
```

```
val add : int -> int -> int
```

If you give the compiler an external context for this function, it will resolve the arguments in terms of that context.

```
> let add a b = a + b
add 2.0 3.0;;
```

```
val add : float -> float -> float
```

However, as the function signature has now been solidified to take two floats and returns another, if you now attempt to use this function with the int type, it will fail.

```
> add 2 3;;
add 2 3;;
^^^^^
C:\Users\Rick\AppData\Local\Temp\stdin(6,5): error FS0001: This expression
was expected to have type
float
but here has type
int
```

Of course, this is less than ideal. Why should you need to write a specific version of our add function for each basic data type? Thankfully, you don't. There is a solution to this problem: the inline keyword and statically resolved type parameters.

# The inline Keyword

Much like in other languages supporting this keyword, when a function is defined with inline the resulting function is injected directly into the locations from which it is called at compile-time. In older languages this was done for the sake of execution speed. In a tight loop, function calls can have significant overhead.

However, with modern processors this has become much less of an issue. These days our processors are often sitting idle, starved for information. The cost of a function call is usually a small drop