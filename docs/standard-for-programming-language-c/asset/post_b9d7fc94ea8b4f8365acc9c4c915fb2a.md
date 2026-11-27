
expression into the object being initialized. If the conversion cannot be done or is ambiguous, the initialization is ill-formed.

- (17.8) — Otherwise, the initial value of the object being initialized is the (possibly converted) value of the initializer expression. Standard conversions (Clause 4) will be used, if necessary, to convert the initializer expression to the cv-unqualified version of the destination type; no user-defined conversions are considered. If the conversion cannot be done, the initialization is ill-formed. When initializing a bit-field with a value that it cannot represent, the resulting value of the bit-field is implementation-defined. [Note: An expression of type “cv1 T” can initialize an object of type “cv2 T” independently of the cv-qualifiers cv1 and cv2.

```
int a;
const int b = a;
const int c = b;
```
— end note ]

- 18 An initializer-clause followed by an ellipsis is a pack expansion (14.5.3).

- 19 If the initializer is a parenthesized expression-list, the expressions are evaluated in the order specified for function calls (5.2.2).

- 20 An object whose initialization has completed is deemed to be constructed, even if no constructor of the object's class is invoked for the initialization. [Note: Such an object might have been value-initialized or initialized by aggregate initialization (8.6.1) or by an inherited constructor (12.6.3). — end note]

## 8.6.1 Aggregates [dcl.init.aggr]

- 1 An aggregate is an array or a class (Clause 9) with
  - (1.1) — no user-provided, explicit, or inherited constructors (12.1),
  - (1.2) — no private or protected non-static data members (Clause 11),
  - (1.3) — no virtual functions (10.3), and
  - (1.4) — no virtual, private, or protected base classes (10.1).

> [Note: Aggregate initialization does not allow accessing protected and private base class' members or constructors. — end note]

- 2 The elements of an aggregate are:
  - (2.1) — for an array, the array elements in increasing subscript order, or
  - (2.2) — for a class, the direct base classes in declaration order followed by the direct non-static data members in declaration order.

- 3 When an aggregate is initialized by an initializer list as specified in 8.6.4, the elements of the initializer list are taken as initializers for the elements of the aggregate, in order. Each element is copy-initialized from the corresponding initializer-clause. If the initializer-clause is an expression and a narrowing conversion (8.6.4) is required to convert the expression, the program is ill-formed. [Note: If an initializer-list is itself an initializer list, the element is list-initialized, which will result in a recursive application of the rules in this section if the element is an aggregate. — end note] [Example:

```
struct A {
int x;
struct B {
int i;
int j;
} b;
} a = { 1, { 2, 3 } };
```

initializes a.x with 1, a.b.i with 2, a.b.j with 3.

```
struct base1 { int b1, b2 = 42; };
struct base2 {
    base2() {
        b3 = 42;
    }
    int b3;
};
struct derived : base1, base2 {
    int d;
};
derived d1{{1, 2}, {}, 4};
derived d2{{}, {}, 4};
```

initializes d1.b1 with 1, d1.b2 with 2, d1.b3 with 42, d1.d with 4, and d2.b1 with 0, d2.b2 with 42, d2.b3 with 42, d2.d with 4. — end example]

- 4 An aggregate that is a class can also be initialized with a single expression not enclosed in braces, as described in 8.6.

- 5 An array of unknown bound initialized with a brace-enclosed initializer-list containing n initializer-clauses, where n shall be greater than zero, is defined as having n elements (8.3.4). [Example:

```
int x[] = { 1, 3, 5 };
```

declares and initializes x as a one-dimensional array that has three elements since no size was specified and there are three initializers. — end example] An empty initializer list {} shall not be used as the initializer-clause for an array of unknown bound.105) [Note: A default member initializer does not determine the bound for a member array of unknown bound. Since the default member initializer is ignored if a suitable mem-initializer is present (12.6.2), the default member initializer is not considered to initialize the array of unknown bound. [Example:

```
struct S {
    int y[] = { 0 };     // error: non-static data member of incomplete type
};
— end example] — end note]
```

- 6 [Note: Static data members and unnamed bit-fields are not considered elements of the aggregate. [Example:

```
struct A {
    int i;
    static int s;
    int j;
    int k: 17;
} a = { 1, 2, 3 };
```

Here, the second initializer 2 initializes a.j and not the static data member A::s; and the third initializer 3 initializes a.k and not the unnamed bit-field before it. — end example] — end note]

- 7 An initializer-list is ill-formed if the number of initializer-clauses exceeds the number of elements to initialize. [Example:

```
char cv[4] = { 'a', 's', 'd', 'f', '\0' };     // error
```

is ill-formed. — end example]

105) The syntax provides for empty initializer-lists, but nonetheless C++ does not have zero length arrays.

- 8 If there are fewer initializer-clauses in the list than there are elements in the aggregate, then each element not explicitly initialized shall be initialized from its default member initializer (9.2) or, if there is no default member initializer, from an empty initializer list (8.6.4). [Example:

```
struct S { int a; const char b; int c; int d = b[a]; };
S ss = { 1, "asdf" };
```

initializes ss.a with 1, ss.b with "asdf", ss.c with the value of an expression of the form int{} (that is, 0), and ss.d with the value of ss.b[ss.a] (that is, 's'), and in

```
struct X { int i, j, k = 42; };
X a[1] = { 1, 2, 3, 4, 5, 6 };
X b[2] = { { 1, 2, 3 }, { 4, 5, 6 } };
```

a and b have the same value — end example]

- 9 If a reference member is initialized from its default member initializer and a potentially-evaluated subexpression thereof is an aggregate member initialization that would use that default member initializer, the program is ill-formed. [Example:

```
struct A;
extern A a;
struct A {
    const A& a1 = { {a,a} }; // OK
    const A& a2 = { A{} }; // error
};
A a{a,a}; // OK
```

— end example]

- 10 If an aggregate class C contains a subaggregate element e with no elements, the initializer-clause for e shall not be omitted from an initializer-list for an object of type C unless the initializer-clauses for all elements of C following e are also omitted. [Example:

```
struct S { } s;
struct A {
    S s1;
    int i1;
    S s2;
    int i2;
    S s3;
    int i3;
} a = {
    {},
    0, // Required initialization
    s,
    0 // Required initialization
    }; // Initialization not required for A::s3 because A::i3 is also not initialized
```

— end example]

- 11 If an incomplete or empty initializer-list leaves a member of reference type uninitialized, the program is ill-formed.

- 12 When initializing a multi-dimensional array, the initializer-clauses initialize the elements with the last (rightmost) index of the array varying the fastest (8.3.4). [Example:

```
int x[2][2] = { 3, 1, 4, 2 };
```

initializes x[0][0] to 3, x[0][1] to 1, x[1][0] to 4, and x[1][1] to 2. On the other hand,

```
float y[4][3] = {
    { 1 }, { 2 }, { 3 }, { 4 }
};
```

initializes the first column of y (regarded as a two-dimensional array) and leaves the rest zero. — end example]

- 13 Braces can be elided in an initializer-list as follows. If the initializer-list begins with a left brace, then the succeeding comma-separated list of initializer-clauses initializes the elements of a subaggregate; it is erroneous for there to be more initializer-clauses than elements. If, however, the initializer-list for a subaggregate does not begin with a left brace, then only enough initializer-clauses from the list are taken to initialize the elements of the subaggregate; any remaining initializer-clauses are left to initialize the next element of the aggregate of which the current subaggregate is an element. [Example:

```
float y[4][3] = {
    { 1, 3, 5 },
    { 2, 4, 6 },
    { 3, 5, 7 },
};
```

is a completely-braced initialization: 1, 3, and 5 initialize the first row of the array y[0], namely y[0][0], y[0][1], and y[0][2]. Likewise the next two lines initialize y[1] and y[2]. The initializer ends early and therefore y[3]'s elements are initialized as if explicitly initialized with an expression of the form float(), that is, are initialized with 0.0. In the following example, braces in the initializer-list are elided; however the initializer-list has the same effect as the completely-braced initializer-list of the above example,

```
float y[4] = {
    1, 3, 5, 2, 4, 6, 3, 5, 7
};
```

The initializer for y begins with a left brace, but the one for y[0] does not, therefore three elements from the list are used. Likewise the next three are taken successively for y[1] and y[2]. — end example]

- 14 All implicit type conversions (Clause 4) are considered when initializing the element with an assignment-expression. If the assignment-expression can initialize an element, the element is initialized. Otherwise, if the element is itself a subaggregate, brace elision is assumed and the assignment-expression is considered for the initialization of the first element of the subaggregate. [Note: As specified above, brace elision cannot apply to subaggregates with no elements; an initializer-clause for the entire subobject is required. — end note] [Example:

```
struct A {
    int i;
    operator int();
};
struct B {
    A a1, a2;
    int z;
};
A a;
B b = { 4, a, a };
```

Braces are elided around the initializer-clause for b.a1.i. b.a1.i is initialized with 4, b.a2 is initialized with a, b.z is initialized with whatever a.operator int() returns. — end example]

- 15 [ Note: An aggregate array or an aggregate class may contain elements of a class type with a user-provided constructor (12.1). Initialization of these aggregate objects is described in 12.6.1. — end note ]

- 16 [Note: Whether the initialization of aggregates with static storage duration is static or dynamic is specified in 3.6.2, 3.6.3, and 6.7. — end note]
