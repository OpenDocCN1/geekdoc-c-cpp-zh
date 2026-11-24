# EXAMPLE 12.30 The functor predicate

Individual terms in Prolog can be created, or their contents extracted, using the built-in predicates functor, arg, and =.. The goal functor(T, F, N) succeeds if and only if T is a term with functor F and arity N:

```
?- functor(foo(a, b, c), foo, 3).
true.
?- functor(foo(a, b, c), F, N).
F = foo,
N = 3.
?- functor(T, foo, 3).
T = foo(_G10, _G37, _G24).
```

In the last line of output, the atoms with leading underscores are placeholders for uninstantiated variables.

# EXAMPLE 12.31 Creating terms at run time

The goal arg(N, T, A) succeeds if and only if its first two arguments (N and T) are instantiated, N is a natural number, T is a term, and A is the Nth argument of T:

```
?- arg(3, foo(a, b, c), A).
A = c.
```

Using functor and arg together, we can create an arbitrary term:

```
?- functor(T, foo, 3), arg(1, T, a), arg(2, T, b), arg(3, T, c).
T = foo(a, b, c).
```

Alternatively, we can use the (infix) =.. predicate, which "equates" a term with a list:

```
?- T =.. [foo, a, b, c].
T = foo(a, b, c).
```

```
?- foo(a, b, c) =.. [F, A1, A2, A3].
F = foo,
A1 = a,
A2 = b,
A3 = c.
```

Note that

```
?- foo(a, b, c) = F(A1, A2, A3).
```

and

```
?- F(A1, A2, A3) = foo(a, b, c).
```