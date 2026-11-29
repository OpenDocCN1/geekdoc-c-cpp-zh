but should first compare the actual (run-time) type of the value with the declared type:

```
|- v1 : T
--------------------------- (E-DOWNCAST)
v1 as T -> v1
```

For example, if we apply the function f above to the argument {a=5,b=true}, then this rule will check (successfully) that |- {a=5,b=true} : {a:Nat}. On the other hand, if we apply f to {b=true}, then the E-DOWNCAST rule will not apply and evaluation will get stuck at this point. This run-time check recovers the type preservation property.

# 15.5.1 EXERCISE [** -] : Prove this. 􀀁

Of course, we lose progress, since a well-typed program can certainly get stuck by attempting to evaluate a bad down-cast. Languages that provide down-casts normally address this issue in one of two ways: either by making a failed down-cast raise a dynamic exception that can be caught and handled by the program (cf. Chapter 14) or else by replacing the down-cast operator by a form of dynamic type test:

```
Γ |- t1 : S      Γ, x:T |- t2 : U      Γ |- t3 : U
---------------------------------------------------------------- (T-TYPETEST)
Γ |- if t1 in T then x <- t2 else t3 : U
```

```
|- v1 : T
--------------------------------------------------------------- (E-TYPETEST1)
if v1 in T then x <- t2 else t3 -> [x -> v1]t2
```

```
|- v1 : T
--------------------------------------------------------------- (E-TYPETEST2)
if v1 in T then x <- t2 else t3 -> t3
```

Uses of down-casts are actually quite common in languages like Java. In particular, down-casts support a kind of “poor-man’s polymorphism.” For example, “collection classes” such as Set and List are monomorphic in Java: instead of providing a type List T (lists containing elements of type T) for every type T, Java provides just List, the type of lists whose elements belong to the maximal type Object. Since Object is a supertype of every other type of objects in Java, this means that lists may actually contain anything at all: when we want to add an element to a list, we simply use subsumption to promote its type to Object. However, when we take an element out of a list, all the typechecker knows about it is that it has type Object. This type does not warrant calling most of the methods of the object, since the type Object mentions only a few very generic methods for printing and such, which are shared by all Java objects. In order to do anything useful with it, we must first downcast it to some expected type T.

It has been argued—for example, by the designers of Pizza (Odersky and Wadler, 1997), GJ (Bracha, Odersky, Stoutamire, and Wadler, 1998), PolyJ (My-