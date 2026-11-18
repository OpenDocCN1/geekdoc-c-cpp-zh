First, to be a viable function, a candidate function shall have enough parameters to agree in number with the arguments in the list.

+   If there are m arguments in the list, all candidate functions having exactly m parameters are viable.

+   A candidate function having fewer than m parameters is viable only if it has an ellipsis in its parameter list (8.3.5). For the purposes of overload resolution, any argument for which there is no corresponding parameter is considered to “match the ellipsis” (13.3.3.1.3).

+   A candidate function having more than m parameters is viable only if the (m+1)-st parameter has a default argument (8.3.6).131) For the purposes of overload resolution, the parameter list is truncated on the right, so that there are exactly m parameters.

Second, for F to be a viable function, there shall exist for each argument an implicit conversion sequence (13.3.3.1) that converts that argument to the corresponding parameter of F. If the parameter has reference type, the implicit conversion sequence includes the operation of binding the reference, and the fact that an lvalue reference to non-const cannot be bound to an rvalue and that an rvalue reference cannot be bound to an lvalue can affect the viability of the function (see 13.3.3.1.4).

# 13.3.3 Best viable function

[over.match.best]

Define ICSi(F) as follows:

+   If F is a static member function, ICSi(F) is defined such that ICSi(F) is neither better nor worse than ICSi(G) for any function G, and, symmetrically, ICSi(G) is neither better nor worse than ICSi(F)132); otherwise,

+   let ICSi(F) denote the implicit conversion sequence that converts the i-th argument in the list to the type of the i-th parameter of viable function F. 13.3.3.1 defines the implicit conversion sequences and 13.3.3.2 defines what it means for one implicit conversion sequence to be a better conversion sequence than another.

Given these definitions, a viable function F1 is defined to be a better function than another viable function F2 if for all arguments i, ICSi(F1) is not a worse conversion sequence than ICSi(F2), and then

+   for some argument j, ICSj(F1) is a better conversion sequence than ICSj(F2), or, if not that,

+   the context is an initialization by user-defined conversion (see 8.5, 13.3.1.5, and 13.3.1.6) and the standard conversion sequence from the return type of F1 to the destination type (i.e., the type of the entity being initialized) is a better conversion sequence than the standard conversion sequence from the return type of F2 to the destination type. [Example:

```
struct A {
    A();
    operator int();
    operator double();
} a;
int i = a;       // a.operator int() followed by no conversion
                 // is a conversion to a.operator double() followed by
float x = a;     // ambiguous: both possibilities require conversions,
                 // and neither is better than the other
```

131) According to 8.3.6, parameters following the (m+1)-st parameter must also have default arguments.

132) If a function is a static member function, this definition means that the first argument, the implied object argument, has no effect in the determination of whether the function is better or worse than any other function.