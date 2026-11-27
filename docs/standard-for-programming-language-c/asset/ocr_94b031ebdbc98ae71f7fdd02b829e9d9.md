```
constepr void square(int &x); // OK: declaration
constepr int bufsz = 1024; // OK: definition
constepr struct pixel {} // error: pixel is a type
{
int x;
int y;
constepr pixel(int); // OK: declaration
};
constepr pixel::pixel(int a) // OK: definition
: { (a), y(x)
{ square(x); }
constepr pixel small(2); // error: square not defined, so small(2)
// not constant (5.20) so constexpr not satisfied

constepr void square(int &x) // OK: definition
{
x *= x;
}
constepr pixel large(4); // OK: square defined
int next(constepr int x) { // error: not for parameters
return x + 1;
}
extern constexpr int messz; // error: not a definition
-- end example --
```

+   2 A constexpr specifier used in the declaration of a function that is not a constructor declares that function to be a constexpr function. Similarly, a constexpr specifier used in a constructor declaration declares that constructor to be a constexpr constructor.

+   3 The definition of a constexpr function shall satisfy the following requirements:

+   (3.1) — it shall not be virtual (10.3);
+   (3.2) — for a defaulted copy/move assignment, the class of which it is a member shall not have a mutable subobject that is a variant member;
+   (3.3) — its return type shall be a literal type;
+   (3.4) — each of its parameter types shall be a literal type;
+   (3.5) — its function-body shall be = delete, = default, or a compound-statement that does not contain
+   (3.5.1) — an asm-definition,
+   (3.5.2) — a goto statement,
+   (3.5.3) — an identifier label (6.1),
+   (3.5.4) — a try-block, or
+   (3.5.5) — a definition of a variable of non-literal type or of static or thread storage duration or for which no initialization is performed.

```
[Example:
constepr int square(int x)
{ return x * x; } // OK
constepr long long max()
{ return 2147483647; } // OK
constepr int abs(int x) {
if (x < 0)
x = -x;
return x; // OK
}
```