
## 13.3.1.6 Initialization by conversion function for direct reference binding [over.match.ref]

1 Under the conditions specified in 8.6.3, a reference can be bound directly to a glvalue or class prvalue that is the result of applying a conversion function to an initializer expression. Overload resolution is used to select the conversion function to be invoked. Assuming that “reference to cv1 T” is the type of the reference being initialized, and “cv S” is the type of the initializer expression, with S a class type, the candidate functions are selected as follows:

- (1.1) — The conversion functions of S and its base classes are considered. Those non-explicit conversion functions that are not hidden within S and yield type “lvalue reference to cv2 T2” (when initializing an lvalue reference or an rvalue reference to function) or “cv2 T2” or “rvalue reference to cv2 T2” (when initializing an rvalue reference or an lvalue reference to function, where “cv1 T” is reference-compatible (8.6.3) with “cv2 T2”), are candidate functions. For direct-initialization, those explicit conversion functions that are not hidden within S and yield type “lvalue reference to cv2 T2” or “cv2 T2” or “rvalue reference to cv2 T2”, respectively, where T2 is the same type as T or can be converted to type T with a qualification conversion (4.5), are also candidate functions.

2 The argument list has one argument, which is the initializer expression. [ Note: This argument will be compared against the implicit object parameter of the conversion functions. — end note ]

## 13.3.1.7 Initialization by list-initialization [over.match.list]

1 When objects of non-aggregate class type T are list-initialized such that 8.6.4 specifies that overload resolution is performed according to the rules in this section, overload resolution selects the constructor in two phases:

- (1.1) — Initially, the candidate functions are the initializer-list constructors (8.6.4) of the class T and the argument list consists of the initializer list as a single argument.

- (1.2) — If no viable initializer-list constructor is found, overload resolution is performed again, where the candidate functions are all the constructors of the class T and the argument list consists of the elements of the initializer list.

If the initializer list has no elements and T has a default constructor, the first phase is omitted. In copy-list-initialization, if an explicit constructor is chosen, the initialization is ill-formed. [ Note: This differs from other situations (13.3.1.3, 13.3.1.4), where only converting constructors are considered for copy-initialization. This restriction only applies if this initialization is part of the final result of overload resolution. — end note ]

## 13.3.1.8 Class template argument deduction [over.match.class.deduct]

1 A set of functions and function templates is formed comprising:

- (1.1) — For each constructor of the class template designated by the template-name, a function template with the following properties:

  - (1.1.1) — The template parameters are the template parameters of the class template followed by the template parameters (including default template arguments) of the constructor, if any.

  - (1.1.2) — The types of the function parameters are those of the constructor.

  - (1.1.3) — The return type is the class template specialization designated by the template-name and template arguments corresponding to the template parameters obtained from the class template.

- (1.2) — For each deduction-guide, a function or function template with the following properties:

  - (1.2.1) — The template parameters, if any, and function parameters are those of the deduction-guide.

  - (1.2.2) — The return type is the simple-template-id of the deduction-guide.

2 Initialization and overload resolution are performed as described in 8.6 and 13.3.1.3, 13.3.1.4, or 13.3.1.7 (as appropriate for the type of initialization performed) for an object of a hypothetical class type, where the selected functions and function templates are considered to be the constructors of that class type for the purpose of forming an overload set, and the initializer is provided by the context in which class template argument deduction was performed. Each such notional constructor is considered to be explicit if the function or function template was generated from a constructor or deduction-guide that was declared explicit.

3 [ Example:
```cpp
template <class T> struct A {
    explicit A(const T&, ...) noexcept; // #1
    A(T&&, ...); // #2
};
int i;
A a1 = { i, 1 }; // error: explicit constructor #1 selected in copy-list-initialization during deduction,
                 // cannot deduce from non-forwarding rvalue reference in #2
A a2(1, i); // OK, #1 deduces to A<int> and also initializes
A a3(0, i); // OK, #2 deduces to A<int> and also initializes
A a4 = {0, i}; // OK, #2 deduces to A<int> and also initializes
template <class T> A(const T&, const T&) -> A<T>; // #3
template <class T> explicit A(T&&, T&&) -> A<T>; // #4
A a5 = {0, 1}; // error: explicit deduction guide #4 selected in copy-list-initialization during deduction
A a6(0, 1); // OK, #4 deduces to A<int> and #2 initializes
A a7 = {0, i}; // error: #3 deduces to A<int>&, #1 and #2 declare same constructor
A a8(0, i); // error: #3 deduces to A<int>&, #1 and #2 declare same constructor
template <class T> struct B {
    template <class U> using TA = T;
    template <class V> B(U, TA<V>);
};
B b((int*)0, (char*)0); // OK, deduces B<char*>
```
- end example ]

## 13.3.2 Viable functions [over.match.viable]

1 From the set of candidate functions constructed for a given context (13.3.1), a set of viable functions is chosen, from which the best function will be selected by comparing argument conversion sequences for the best fit (13.3.3). The selection of viable functions considers relationships between arguments and function parameters other than the ranking of conversion sequences.

2 First, to be a viable function, a candidate function shall have enough parameters to agree in number with the arguments in the list.

- (2.1) — If there are m arguments in the list, all candidate functions having exactly m parameters are viable.

- (2.2) — A candidate function having fewer than m parameters is viable only if it has an ellipsis in its parameter list (8.3.5). For the purposes of overload resolution, any argument for which there is no corresponding parameter is considered to “match the ellipsis” (13.3.3.1.3) .

- (2.3) — A candidate function having more than m parameters is viable only if the (m+1)-st parameter has a default argument (8.3.6). 130) For the purposes of overload resolution, the parameter list is truncated on the right, so that there are exactly m parameters.

3 Second, for F to be a viable function, there shall exist for each argument an implicit conversion sequence (13.3.3.1) that converts that argument to the corresponding parameter of F. If the parameter has reference type, the implicit conversion sequence includes the operation of binding the reference, and the fact that an lvalue reference to non-const cannot be bound to an rvalue and that rvalue reference cannot be bound to an lvalue can affect the viability of the function (see 13.3.3.1.4).

130) According to 8.3.6, parameters following the (m+1)-st parameter must also have default arguments.

## 13.3.3 Best viable function [over.match.best]

1 Define ICS(F) as follows:

- (1.1) — If F is a static member function, ICS1(F) is defined such that ICS1(F) is neither better nor worse than ICS1(G) for any function G, and, symmetrically, ICS1(G) is neither better nor worse than ICS1(F); 131) otherwise,

- (1.2) — let ICSi(F) denote the implicit conversion sequence that converts the i-th argument in the list to the type of the i-th parameter of viable function F. 13.3.3.1 defines the implicit conversion sequences and 13.3.3.2 defines what it means for one implicit conversion sequence to be a better conversion sequence or worse conversion sequence than another.

Given these definitions, a viable function F1 is defined to be a _better_ function than another viable function F2 if for all arguments i, ICSi(F1) is not a worse conversion sequence than ICSi(F2), and then

- (1.3) — for some argument j, ICSj(F1) is a better conversion sequence than ICSj(F2), or, if not that,

- (1.4) — the context is an initialization by user-defined conversion (see 8.6, 13.3.1.5, and 13.3.1.6) and the standard conversion sequence from the return type of F1 to the destination type (i.e., the type of the entity being initialized) is a better conversion sequence than the standard conversion sequence from the return type of F2 to the destination type. [ _Example:_

```cpp
struct A {
    A();
    operator int();
    operator double();
} a;
int i = a;    // //a.operator int() followed by no conversion is better than
              // //a.operator double() followed by a conversion to int
float x = a;  // //ambiguous: both possibilities require conversions,
              // //and neither is better than the other
```

_— end example_] or, if not that,

- (1.5) — the context is an initialization by conversion function for direct reference binding (13.3.1.6) of a reference to function type, the return type of F1 is the same kind of reference (i.e. lvalue or rvalue) as the reference being initialized, and the return type of F2 is not [ _Example:_

```cpp
template <class T> struct A {
    operator T&();   // ##1
    operator T&&();  // ##2
};
typedef int Fn();
A<Fn> a;     // calls #1
Fn& f = a;   // calls #2
Fn&& rf = a;
```

_— end example_] or, if not that,

- (1.6) — F1 is generated from a deduction-guide (13.3.1.8) and F2 is not [ _Example:_

```cpp
template <class T> struct A
    A(T, int*);   // ##1
```

131) If a function is a static member function, this definition means that the first argument, the implied object argument, has no effect in the determination of whether the function is better or worse than any other function.
