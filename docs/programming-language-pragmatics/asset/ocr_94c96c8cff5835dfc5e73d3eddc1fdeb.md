```
{
    element& e = ruby.chemical_composition.elements[1];
    e.name = "Al";
    e.atomic_number = 13;
    e.atomic_weight = 26.98154;
    e.metallic = true;
}
```

EXAMPLE 9.18
Returning a reference from a function

Aside from function parameters, however, the most important use of references in C++ is for function returns. Section C.8.7 explains how references are used for I/O in C++. The overloaded << and >> operators return a reference to their first argument, which can in turn be passed to subsequent << or >> operations. The syntax

```
cout << a << b << c;
```

is short for

```
((cout.operator<<(a)).operator<<(b)).operator<<(c);
```

Without references, << and >> would have to return a pointer to their stream:

```
((cout.operator<<(a))->operator<<(b))->operator<<(c);
```

or

```
*(*(cout.operator<<(a)).operator<<(b)).operator<<(c);
```

This change would spoil the cascading syntax of the operator form:

```
*(*(cout << a) << b) << c;
```

Like pointers, references returned from functions introduce the opportunity to create dangling references in a language (like C++) with limited extent for local variables. In our I/O example, the return value is the same stream that was passed into operator<< as a parameter; since this obviates the function invocation, continued use of the reference is safe.

It should be noted that the ability to return references is not new in C++. Algol 68 provides the same capability. The object-oriented features of C++, and its operator overloading, make reference returns particularly useful.