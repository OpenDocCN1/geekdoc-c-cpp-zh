```
public String remove() {
    // P: length X of list starting from top is > 0
    Node n = top;
    top = n.getLink();
    return n.getData();
    // Q: length of list starting from top = X - 1
}
```

How can you prove that the assertions in a method are correct? This is just another way of asking that critical question: How can you prove that a method is correct with respect to its specification? How can you prove that a sort really sorts, that a search really finds, that an autopilot really pilots? To reason about assertions, you need to understand how each statement affects them. For example, when you know an assertion P holds before statement S, what is the strongest assertion you can make after statement S? This is really a question about the semantics of S. An axiomatic semantics defines the semantics of a language in a way that is useful for reasoning about assertions.

An axiomatic semantics might define an assertion transformer for each statement S. One way is to give a function sp(P,S) that computes the strongest postcondition, the strongest assertion you can make after statement S given that assertion P is true before S. An alternative, and often more useful, formulation is to ask the question in the opposite direction: given some assertion Q that is desired to hold after statement S, what is the weakest assertion that must hold before S to guarantee it? An axiomatic semantics might define a function wp(S,Q) that computes the weakest precondition, the minimum assertion the programmer must establish before executing statement S so that assertion Q will be true after S.

An axiomatic semantics might express the properties of a statement S in terms of Hoare triples, which look like this:

{P} S {Q}

This says that if the assertion P, the precondition, is true before the statement S is executed, then the assertion Q, the postcondition, is true afterwards. (Some forms work with partial correctness. The reading then is that if P is true before, and if S completes, then Q is true afterwards.) An axiomatic semantics might give rules of inference for Hoare triples, like this one for an if statement:

```
{E_i ^ P} S_i {Q} {¬E_i ^ P} S_i {Q}
-------------------------------------
{P} if E_i then S_i else S_i {Q}
```

An axiomatic semantics must work with a specific vocabulary of assertions. This is rarely intended to be a vocabulary that can capture every detail of program exe-