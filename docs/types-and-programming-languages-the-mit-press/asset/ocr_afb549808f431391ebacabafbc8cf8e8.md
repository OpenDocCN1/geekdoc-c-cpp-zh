# References

Not all type constructors are covariant or contravariant. The Ref constructor, for example, must be taken to be invariant in order to preserve type safety.

```
S1 <: T1   T1 <: S1
--------------------
   Ref S1 <: Ref T1
(S-REF)
```

For Ref S1 to be a subtype of Ref T1, we demand that S1 and T1 be equivalent under the subtype relation—each a subtype of the other. This gives us the flexibility to rerecord the fields of records under a Ref constructor—for example, Ref {a:Bool; b:Nat} <: Ref {b:Nat; a:Bool}—but nothing more.

The reason for this very restrictive subtyping rule is that a value of type Ref T1 can be used in a given context in two different ways: for both reading (!) and writing (:=). When it is used for reading, the context expects to obtain a value of type T1, so if the reference actually yields a value of type S1 then we need S1 <: T1 to avoid violating the context's expectations. On the other hand, if the same reference cell is used for writing, then the new value provided by the context will have type T1. If the actual type of the reference is Ref S1, then someone else may later read this value and use it as an S1; this will be safe only if T1 <: S1.

# 15.5.2 Exercise(⋆ +-): (1) Write a short program that will fail with a run-time type error (i.e., its evaluation will get stuck) if the first premise of S-REF is dropped. (2) Write another program that will fail if the second premise is dropped. □

# Arrays

Clearly, the motivations behind the invariant subtyping rule for references also apply to arrays, since the operations on arrays include forms of both dereferencing and assignment.

```
S1 <: T1   T1 <: S1
--------------------
 Array S1 <: Array T1
(S-ARRAY)
```

Interestingly, Java actually permits covariant subtyping of arrays:

```
S1 <: T1
---------
Array S1 <: Array T1
(S-ARRAYJAVA)
```

(in Java syntax, S1 [] <: T1 []). This feature was originally introduced to compensate for the lack of parametric polymorphism in the typing of some basic operations such as copying parts of arrays, but is now generally considered a flaw in the language design, since it seriously affects the performance of programs involving arrays. The reason is that the unsound subtyping rule must be compensated with a run-time check on every assignment to any array, to