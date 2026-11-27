unnamed data member of the closure type, cast (5.4) to the type of this. [Note: The cast ensures that the transformed expression is a prvalue. — end note] [Example:

```
void f(const int*);
void g() {
    const int N = 10;
    [=] {
        int arr[N]; // OK: not an odr-use, refers to automatic variable
        f(arr); // OK: causes N to be captured; &N points to
                // the corresponding member of the closure type
    };
}
```

— end example]

18 An entity is captured by reference if it is implicitly or explicitly captured but not captured by copy. It is unspecified whether additional unnamed non-static data members are declared in the closure type for entities captured by reference. If declared, such non-static data members shall be of literal type. [Example:

```
// The inner closure type must be a literal type regardless of how reference captures are represented.
static_assert([] (int n) { return [&n] { return +n; }(); }(&3) == 4);
```

— end example] A bit-field or a member of an anonymous union shall not be captured by reference.

19 If a lambda-expression m2 captures an entity and that entity is captured by an immediately enclosing lambda-expression m1, then m2's capture is transformed as follows:

+   (19.1) — if m1 captures the entity by copy, m2 captures the corresponding non-static data member of m1's closure type;

+   (19.2) — if m1 captures the entity by reference, m2 captures the same entity captured by m1.

[Example: The nested lambda expressions and invocations below will output 123234.

```
int a = 1, b = 1, c = 1;
auto m1 = [a, b, &c]() mutable {
    auto m2 = [a, b, &c]() mutable {
        std::cout << a << b << c;
        a = 4; b = 4; c = 4;
    };
    m2();
    a = 3; b = 3; c = 3;
};
m2();
a = 2; b = 2; c = 2;
std::cout << a << b << c;
```

— end example]

20 Every occurrence of decltype((x)) where x is a possibly parenthesized id-expression that names an entity of automatic storage duration is treated as if x were transformed into an access to a corresponding data member of the closure type that would have been declared if x were an odr-use of the denoted entity. [Example:

```
void f3() {
    float x, &r = x;
    [=] {
        decltype(x) y1; // x and r are not captured (appearance in a decltype operand is not an odr-use)
        decltype((x)) y2 = y1; // y1 has type float
        decltype(r) r1 = y1; // y2 has type float const& because this lambda is not mutable and x is an lvalue
        decltype((r)) r2 = y2; // r1 has type float (transformation not considered)
    };
};
```