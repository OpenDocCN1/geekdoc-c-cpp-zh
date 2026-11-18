# C.2.2 Clause 7: standard conversions [diff.cpp03.conv]

**Change:** Only literals are integer null pointer constants.

**Rationale:** Removing surprising interactions with templates and constant expressions.

**Effect on original feature:** Valid C++ 2003 code may fail to compile or produce different results in this International Standard, as the following example illustrates:

```
void f(void *); // #1
void f(...); // #2
template<int N> void g() {
    f(0##N); // calls #2: used to call #1
}
```

# C.2.3 Clause 8: expressions [diff.cpp03.expr]

**Change:** Specify rounding for results of integer / and %.

**Rationale:** Increase portability, C99 compatibility.

**Effect on original feature:** Valid C++ 2003 code that uses integer division rounds the result toward 0 or toward negative infinity, whereas this International Standard always rounds the result toward 0.

**Change:** `&&` is valid in a `type-name`.

**Rationale:** Required for new features.

**Effect on original feature:** Valid C++ 2003 code may fail to compile or produce different results in this International Standard, as the following example illustrates:

```
bool b1 = new int && false; // previously false, now ill-formed
struct S { operator int() {}; };
bool b2 = &S::operator int && false; // previously false, now ill-formed
```

# C.2.4 Clause 10: declarations [diff.cpp03.dcl.dcl]

**Change:** Remove `auto` as a storage class specifier.

**Rationale:** New feature.

**Effect on original feature:** Valid C++ 2003 code that uses the keyword `auto` as a storage class specifier may be invalid in this International Standard. In this International Standard, `auto` indicates that the type of a variable is to be deduced from its initializer expression.

# C.2.5 Clause 11: declarators [diff.cpp03.dcl.decl]

**Change:** Narrowing restrictions in aggregate initializers.

**Rationale:** Catches bugs.

**Effect on original feature:** Valid C++ 2003 code may fail to compile in this International Standard. For example, the following code is valid in C++ 2003 but invalid in this International Standard because `double` to `int` is a narrowing conversion:

```
int x[] = { 2.0 };
```

# C.2.6 Clause 15: special member functions [diff.cpp03.special]

**Change:** Implicitly-declared special member functions are defined as deleted when the implicit definition would have been ill-formed.

**Rationale:** Improves template argument deduction failure.