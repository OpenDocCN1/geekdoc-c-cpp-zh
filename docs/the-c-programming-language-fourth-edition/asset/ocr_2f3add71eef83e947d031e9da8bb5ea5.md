```
struct Square {
constexpr int operator()(int i) { return i*i; }
};
```

```
struct Cube {
constexpr int operator()(int i) { return i*i*i; }
};
```

We might try the familiar if-statement:

```
if (My_cond<T>())
using Type = Square;
// error : declaration as if-statement branch
else
using Type = Cube;
// error : declaration as if-statement branch
Type x;
// error : Type is not in scope
```

A declaration cannot be the only statement of a branch of an if-statement (§6.3.4, §9.4.1), so this will not work even though My_cond<T>() is computed at compile time. Thus, an ordinary if-statement is useful for ordinary expressions, but not for type selection.

Let us try an example that doesn't invlve defining a variable:

```
Conditional<My_cond<T>(),Square,Cube>{}(99);
```