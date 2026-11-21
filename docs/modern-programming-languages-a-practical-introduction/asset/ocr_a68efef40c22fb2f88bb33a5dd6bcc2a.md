The underscore pattern matches everything. At the other extreme, you can make a pattern that matches just one thing—a constant. The next example defines a function f that only works if its parameter is the integer constant 0:

```
- fun f 0 = "yes";
Warning: match nonexhaustive
  0 => ...
val f = fn : int -> string
- f 0;
val it = "yes" : string
```

The function f returns the string value "yes" if applied to the constant 0. No other application of the function is defined. Almost any constant can be used as a pattern. The only restriction is that it must be of an equality-testable type. You can't use real constants as patterns.

The ML language system showed f's type as int -> string, but it gave the warning message "match nonexhaustive." The language system is warning us that we defined f without using patterns that cover the whole domain type (in this case, the integers). So we have defined f in a way that can lead to runtime errors. If f is called on an integer value that isn't 0, it won't work.

```
- f 0;
val it = "yes" : string
- f 1;
uncaught exception Match [nonexhaustive match failure]
```

# 7.4 Complex Patterns

Any list of patterns is a legal pattern. For example, this function selects and returns the first element from a list of two elements:

```
- fun f [a, _] = a;
Warning: match nonexhaustive
  a :: ... :: nil => ...
val f = fn : 'a list -> 'a
- f [#"e", #"g"];
val it = #"e" : char
```

In the example, [a, _] is the pattern for f's parameter. Note the square brackets—this is a list, not a tuple. The pattern [a, _] matches any list of exactly two items and introduces the variable a (bound to the first element of the list). This is, again, a nonexhaustive function definition; the domain includes lists of any type, but the function will fail if a list has more or less than two elements.