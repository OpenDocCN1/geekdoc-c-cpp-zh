To reason about the intermediate steps of a computation, a less abstract form of operational semantics can be used. A structural operational semantics (or SOS), also called a small-step operational semantics, specifies a computation as a series of smaller steps. There are still rules, much like a natural semantics, but the relation those rules define is the relation between one state of the computation and the next. A structural operational semantics specifies an infinite sequence of states for infinite computations.

If the steps are small enough, and the conditions for each step simple enough, a structural operational semantics can begin to look more and more like an implementation of an interpreter. It interprets a program by applying rules to transform each state to the next until a final state is reached. The states are still rather abstract, however. The interpreter is for an abstract machine designed to simplify interpretation, rather than for a machine designed to make execution efficient.

An operational semantics is especially useful for guiding the development of real interpreters and compilers and for proving them correct.

# Axiomatic Semantics

A common programming technique is the use of assertions. At key points in the code, the programmer places statements about things that he or she expects to be true. For example, here is the remove method from the Stack class of Chapter 15:

```
public String remove() {
    Node n = top;
    top = n.getLink();
    return n.getData();
}
```

This method only works if there is something on the stack when it is called, so an assertion like this might be added:

```
public String remove() {
    assert(top != null);
    Node n = top;
    top = n.getLink();
    return n.getData();
}
```

The assert method might do something like print an error message or throw an exception if the assertion being tested turns out to be false. Even if assert does nothing, however, the assertion still has value as documentation. Such assertions might even be used to document some other important properties of the method: