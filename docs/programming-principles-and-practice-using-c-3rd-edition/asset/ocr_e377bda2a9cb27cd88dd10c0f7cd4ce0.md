constructed in the order in which they are defined (that is, program_name before v) and destroyed in the reverse order (that is, v before program_name).

When someone calls f(), first s is constructed; that is, s is initialized to the empty string. It will live until we return from f().

Each time we enter the block that is the body of the while-statement, stripped and not_letters are constructed. Since stripped is defined before not_letters, stripped is constructed before not_letters. They live until the end of the loop, where they are destroyed in the reverse order of construction (that is, not_letters before stripped) before the condition is reevaluated. So, if ten strings are seen before we encounter the string quit, stripped and not_letters will each be constructed and destroyed ten times.

Each time we reach the for-statement, x is constructed. Each time we exit the for-statement, x is destroyed before we reach the v.push_back(stripped); statement.

Please note that compilers (and linkers) are clever beasts and they are allowed to – and do – optimize code as long as the results are equivalent to what we have described here. In particular, compilers are clever at not allocating and deallocating memory more often than is really necessary. For example, only one stripped is ever used at any time, so the stack frame for f() will contain space for just one stripped which will be reused repeatedly.

# ## 7.5.1 Expression evaluation

The order of evaluation of sub-expressions is governed by rules designed to please an optimizer rather than to make life simple for the programmer. That’s unfortunate, but you should avoid complicated expressions anyway, and there is a simple rule that can keep you out of trouble: if you change the value of a variable in an expression, don’t read or write it twice in that same expression.

For example:

```
f(++i,++i); // don’t: undefined order of evaluation
x = ++i + i; // don’t: undefined order of evaluation
z = f(x)(g(y) // don’t if the order of f(x) and g(y) matters
h(f(x),g(y)) // don’t if the order of f(x) and g(y) matters
```

Unfortunately, not all compilers warn if you write such bad code; it’s bad because you can’t rely on the results being the same if you move your code to another computer, use a different compiler or use a different optimizer setting. Compilers really differ for such code; just don’t do it.

Fortunately, some order has been imposed. The order of evaluation is left-to-right for x, x->y, x[y], x.(*y), x->*y, x++, x--, x&&y, and x||y. For assignments (e.g., x=y and x+=y), the order is right-to-left. That actually makes most sensible constructs behave as one would naively expect. For example:

```
if (0<x && x[v[i]]=0) ... // v[i] will never be executed for x<0
v[i] = ++i; // i will be incremented before being used as a subscript
cout << ++i << ' ' << ++i; // will print "2 3" if invoked with i==1
```

For &&, the second (right-hand) operand is not executed unless the first (left-hand) operand is true. Similarly, for ||, the second operand is not executed unless the first operand is false. This is sometimes called short-circuit evaluation.