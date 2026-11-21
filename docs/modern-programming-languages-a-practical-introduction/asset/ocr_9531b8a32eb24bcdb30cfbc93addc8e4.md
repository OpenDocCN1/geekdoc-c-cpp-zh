To answer that, you have to remember the procedural behavior of the not predicate. Starting with the goal sibling (X, Y), the Prolog system unifies it with the head of the sibling rule. That generates this new list of goals:

```
not (X-Y), parent (P,X), parent (P,Y).
```

Then it starts on the first goal in the list, not (X-Y). To prove this, it sees whether the goal X=Y will fail. It will not fail, of course, since X and Y are unbound variables. It is perfectly possible to find bindings for X and Y for which X=Y. Since X=Y succeeds, not (X-Y) fails. Since that goal fails, the entire query fails.

The problem here occurs because the variables X and Y are unbound when the not goal is attempted. This can be fixed simply by reordering the conditions of the rule. Rewrite the sibling rule like this:

```
sibling (X,Y) :- parent (P,X), parent (P,Y), not (X=Y).
```

Declaratively, listing the conditions in a different order changes nothing. Procedurally, it makes a great deal of difference.

```
?- sibling (X,Y).
X = kim,
Y = kent ;
X = kent,
Y = kim ;
X = margaret,
Y = jean ;
X = jean,
Y = margaret ;
false.
```

Using the new rule, Prolog already has bindings for X and Y by the time it gets to the not goal. For example, for the first solution above, Prolog has already bound X to kim and Y to kent by the time it gets to the not goal, so it has only to prove not (kim-kent).

# 19.10 What Prolog Is Good For

So far the examples in this chapter have been quite pedestrian, and you may be wondering what Prolog is really good for. This section gives an example of the kind of problem that is easier to solve with Prolog than with ML or Java.