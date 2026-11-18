```
int next(constepr int x) { // error: not for parameters
    return x * 1;
}
extern constexpr int nemsz; // error: not a definition
end example]
```

2 A constexpr specifier used in the declaration of a function that is not a constructor declares that function to be a constexpr function. Similarly, a constexpr specifier used in a constructor declaration declares that constructor to be a constexpr constructor. constexpr functions and constexpr constructors are implicitly inline (7.1.2).

3 The definition of a constexpr function shall satisfy the following constraints:

+   - it shall not be virtual (10.3);
+   - its return type shall be a literal type;
+   - each of its parameter types shall be a literal type;
+   - its function-body shall be = delete, = default, or a compound-statement that contains only
+     - null statements,
+     - static_assert-declarations
+     - typedef declarations and alias-declarations that do not define classes or enumerations,
+     - using-declarations,
+     - using-directives,
+     - and exactly one return statement;
+   - every constructor call and implicit conversion used in initializing the return value (6.6.3, 8.5) shall be one of those allowed in a constant expression (5.19).

[Example:

```
constexpr int square(int x)
{ return x * x; } // OK
constexpr long long max()
{ return 2147483647; } // OK
constexpr int abs(int x)
{ return x < 0 ? -x : x; } // OK
constexpr void f(int x) // error: return type is void
{ /* ... */ }
constexpr int prev(int x)
{ return --x; } // error: use of decrement
constexpr int g(int x, int n) { // error: body not just "return expr"
    int r = 1;
    while (--n > 0) r *= x;
    return r;
}
```

— end example]

4 In a definition of a constexpr constructor, each of the parameter types shall be a literal type. In addition, either its function-body shall be = delete or = default or it shall satisfy the following constraints:

+   - the class shall not have any virtual base classes;

§ 7.1.5