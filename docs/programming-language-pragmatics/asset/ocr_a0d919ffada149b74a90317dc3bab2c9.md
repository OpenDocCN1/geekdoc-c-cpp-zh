```
class int_func {
public:
    virtual int operator()(int i) = 0;
};
class plus_x : public int_func {
    const int x;
public:
    plus_x(int n) : x(n) { }
    virtual int operator()(int i) { return i + x; }
};
...
plus_x f(2);
cout << f(3) << "\n"; // prints 5
```

Object f could also be passed to any function that expected a parameter of class int_func.

# 3.6.4 Lambda Expressions

In most of our examples so far, closures have corresponded to subroutines that were declared—and named—in the usual way. In the Scheme code of Example 3.32, however, we saw an anonymous function—a lambda expression. Similarly, in Example 3.35, we saw an anonymous delegate in C#. That example can be made even simpler using C#'s lambda syntax:

EXAMPLE 3.37 A lambda expression in C#

```
static IntFunc PlusY(int y) {
return i => i + y;
}
```

Here the keyword delegate of Example 3.35 has been replaced by an => sign that separates the anonymous function's parameter list (in this case, just i) from its body (the expression i + y). In a function with more than one parameter, the parameter list would be parenthesized; in a longer, more complicated function, the body could be a code block, with one or more explicit return statements.

The term "lambda expression" comes from the lambda calculus, a formal notation for functional programming that we will consider in more detail in Chapter 11. As one might expect, lambda syntax varies quite a bit from one language to another:

EXAMPLE 3.38 Variety of lambda syntax

```
(lambda (i j) (> i j) i j)    ; Scheme
(int i, int j) => i > j ? i : j   // C#
fun i j -> if i > j then i else j   (* OCaml *)
~(i, j){ i > j ? i : j }    # Ruby
```

Each of these expressions evaluates to the larger of two parameters.