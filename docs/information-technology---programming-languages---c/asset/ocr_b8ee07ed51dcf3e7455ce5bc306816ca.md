```
struct D2 : B2 {
using B2::B2;
};
```

The candidate set of inherited constructors in D1 for B1 is

+   — B1(const B1&)
+   — B1(B1&&)
+   — B1(int)

The set of constructors present in D1 is

+   — D1(), implicitly-declared default constructor, ill-formed if odr-used
+   — D1(const D1&), implicitly-declared copy constructor, not inherited
+   — D1(D1&&), implicitly-declared move constructor, not inherited
+   — D1(int), implicitly-declared inheriting constructor

The candidate set of inherited constructors in D2 for B2 is

+   — B2(const B2&)
+   — B2(B2&&)
+   — B2(int = 13, int = 42)
+   — B2(int = 13)
+   — B2()

The set of constructors present in D2 is

+   — D2(), implicitly-declared default constructor, not inherited
+   — D2(const D2&), implicitly-declared copy constructor, not inherited
+   — D2(D2&&), implicitly-declared move constructor, not inherited
+   — D2(int, int), implicitly-declared inheriting constructor
+   — D2(int), implicitly-declared inheriting constructor

— end example]

7 [ Note: If two using-declarations declare inheriting constructors with the same signatures, the program is ill-formed (9.2, 13.1), because an implicitly-declared constructor introduced by the first using-declaration is not a user-declared constructor and thus does not preclude another declaration of a constructor with the same signature by a subsequent using-declaration. [ Example:

```
struct B1 {
B1(int);
};
```

```
struct B2 {
B2(int);
};
```

```
struct D1 : B1, B2 {
```

§ 12.9