one containing a stupid cast. For example, consider the following, which uses classes A and B as defined in §19.2:

```
(A)(Object)new B() — (A)new B()
```

We indicate the special nature of stupid casts by including the hypothesis stupid warning in the type rule for stupid casts (T-StupidCast); an FJ typing corresponds to a legal Java typing only if it does not contain this rule.

Typing statements for method declarations have the form M OK in C, read “method declaration M is well formed if it occurs in class C.” It uses the term typing relation on the body of the method, where the free variables are the parameters of the method with their declared types, plus the special variable this with type C.

Typing statements for class declarations have the form CL OK, read “class declaration CL is well formed.” It checks that the constructor applies super to the fields of the superclass and initializes the fields declared in this class, and that each method declaration in the class is ok.

The type of a term may depend on the type of any methods it invokes, and the type of a method depends on the type of a term (its body), so it behooves us to check that there is no ill-defined circularity here. Indeed there is none: the circle is broken because the type of each method is explicitly declared. It is possible to load the class table and use it for typechecking before all the classes in it have been checked, so long as each class is eventually checked.

+   19.4.2 EXERCISE [**]: A number of design decisions in FJ are dictated by the desire to make it a subset of Java, in the sense that every well- or ill-typed FJ program is well- or ill-typed as a Java program, and the well-typed programs behave the same. Suppose this requirement were dropped—i.e., suppose all we wanted was a Java-like core calculus. How would you change the design of FJ to make it simpler or more elegant? □

+   19.4.3 EXERCISE (RECOMMENDED, *** +-): The operation of assigning a new value to the field of an object is omitted from FJ to simplify its presentation, but it can be added without changing the basic character of the calculus very much. Do this, using the treatment of references in Chapter 13 as a model. □

+   19.4.4 EXERCISE [*** +-]: Extend FJ with analogs of Java's raise and try forms, using the treatment of exceptions in Chapter 14 as a model. □

+   19.4.5 EXERCISE [** +-]: FJ, like full Java, presents the typing relation in algorithmic form. There is no subsumption rule; instead, several of the other rules include subtyping checks among their premises. Can the system be reformulated in a more declarative style, dropping most or all of these premises in favor of a single subsumption rule? □