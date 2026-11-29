is a direct statement of the test “Does p point to a valid object (assuming proper initialization)?”

and is equivalent to

```
if (p != nullptr) // ...
```

Note that a “plain” enum can be implicitly converted to an integer and then to a bool, whereas an enum class cannot (§8.4.1). For example:

# Section 9.4.1

# if Statements 229

```
enum E1 { a, b };
enum class E2 { a, b };
void f(E1 x, E2 y)
{

if (x)
// OK
// ...

if (y)
// error : no conversion to bool
// ...

if (y==E2::a)
// OK
// ...
```