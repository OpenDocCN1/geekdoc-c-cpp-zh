section if the element is an aggregate. — end note ] [Example:

```
```cpp
struct A {
    int x;
    struct B {
        int i;
        int j;
    } b;
} a = { 1, { 2, 3 } };
```
```

initializes a.x with 1, a.b.i with 2, a.b.j with 3.

```
```cpp
struct base1 { int b1, b2 = 42; };
struct base2() {
    b3 = 42;
}
int b3;
struct derived : base1, base2 {
    int d;
};
```
```

initializes d1.b1 with 1, d1.b2 with 2, d1.b3 with 42, d1.d with 4, and d2.b1 with 0, d2.b2 with 42, d2.b3 with 42, d2.d with 4. — end example]

4 An aggregate that is a class can also be initialized with a single expression not enclosed in braces, as described in 11.6.

5 An array of unknown bound initialized with a brace-enclosed initializer-list containing n initializer-clauses, where n shall be greater than zero, is defined as having n elements (11.3.4). [Example:

```
```cpp
int x[] = { 1, 3, 5 };
```
```

declares and initializes x as a one-dimensional array that has three elements since no size was specified and there are three initializers. — end example] An empty initializer list {} shall not be used as the initializer-clause for an array of unknown bound.105) [Note: A default member initializer does not determine the bound for a member array of unknown bound. Since the default member initializer is ignored if a suitable mem-initializer is present (15.6.2), the default member initializer is not considered to initialize the array of unknown bound. [Example:

```
```cpp
struct S {
    int y[] = { 0 };     // error: non-static data member of incomplete type
};
```
```

— end example] — end note]

6 [Note: Static data members and unnamed bit-fields are not considered elements of the aggregate. [Example:

```
```cpp
struct A {
    int i;
    static int s;
    int j;
    int i17;
    int k;
} a = { 1, 2, 3 };
```
```

105) The syntax provides for empty initializer-lists, but nonetheless C++ does not have zero length arrays.