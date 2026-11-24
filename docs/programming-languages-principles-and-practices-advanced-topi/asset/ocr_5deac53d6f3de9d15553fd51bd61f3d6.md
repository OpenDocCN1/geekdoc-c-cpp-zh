(b) A 1997 addition to the ML module system is the opaque signature declaration, which uses the symbol :> instead of just the colon in a signature constraint:

```
structure Queue1:> QUEUE =
  struct
  ...
  end;
```

Show that the use of this opaque signature suppresses all details of the Queue type and that an ordinary list can now be used with complete safety.

+   11.30 The functor OListFun defined in Section 11.7.4 is not safe, in that it exposes the internal details of the Queue type to clients, and allows clients full access to these details.

+   (a) Explain why. (Hint: See the previous exercise.)

+   (b) Could we use an opaque signature declaration to remove this problem, as we did in the previous exercise? Explain.

+   11.31 An implementation of abstract data type bstree of Exercise 11.17 is unsafe if it exports all the listed operations: A client can destroy the order property by improper use of the operations.

+   (a) Which operations should be exported and which should not?

+   (b) Discuss the problems this may create for an implementation and the best way to handle it in C, Ada, or ML.

+   (c) Write an implementation in C, Ada, or ML based on your answer to part (b).

+   11.32 Can the integers be used as a model for the Boolean data type? How do the integers differ from the initial algebra for this data type?

+   11.33 A canonical form for elements of an algebra is a way of writing all elements in a standard, or canonical, way. For example, the initial algebra for the queue algebraic specification has the following canonical form for its elements:

```
enqueue(enqueue(... enqueue(create,a1) ... ,an-1),an)
```

Show that any element of the initial algebra can be put in this form, and use the canonical form to show that the initial and final semantics of a queue are the same.

+   11.34 Given the following algebraic specification:

```
type Item imports boolean

operations:
  create: Item
  push: Item Item
  empty: Item boolean

variables: s: Item;

axioms:
  empty(create) = true
  empty(push(s)) = false
```