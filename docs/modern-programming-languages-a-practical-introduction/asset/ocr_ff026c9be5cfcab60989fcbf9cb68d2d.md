head :| taila matches any list that contains at least one element, binds the variable head to the first element, and binds the variable taila to the rest of the list. In the Prolog append predicate, the term .(Head, TailA) (which in the example was written as [Head|TailA]) does pretty much the same thing. It unifies with any list at least one element, binding Head to the first element and TailA to the rest of the list.

One difference between the two implementations is that the ML version explicitly tests whether b=c (in the first alternative) and whether heada=headc (in the second alternative). The Prolog version performs the same tests more compactly by using the same variable more than once in a term. ML does not allow the same variable to appear more than once in a pattern. The Prolog version could be rewritten to avoid using this trick.

```
append([], B, C) :- B = C.
append([HeadA|TailA], B, [HeadC|TailC]) :-
   Heada = HeadC,
   append(TailA, B, TailC).
```

This looks more like the ML version, but it is not a natural style for Prolog.

Another difference is that the ML version has to explicitly return either true or false. That is why the third alternative in the ML definition is required—so that the function will return false if the parameters do not match either of the patterns for the first two alternatives. In Prolog you only say what to do to make a proof succeed; you do not have to show all the ways in which it can fail. If you try to prove something that does not match either the append fact or the head of the append rule, the Prolog system fails to prove it and simply says false.

There is a more profound difference between the two implementations. The Prolog version is much more flexible. It can, for example, be used to find any one of the parameters given the other two. The ML version works only on fully instantiated parameters. It can decide whether append([1], [2], [1,2]) is true, but it cannot be used to find the x for which append([1], [2], x) is true. Naturally, it would be possible to write a function to compute the result of that particular kind of goal:

```
fun append (nil, b) = b
   | append (head::taila, b) = head :: append(taila, b);
```

But the new function is still useful for one kind of goal only.

Prolog has a number of other predefined predicates for lists. Here are a few important ones: