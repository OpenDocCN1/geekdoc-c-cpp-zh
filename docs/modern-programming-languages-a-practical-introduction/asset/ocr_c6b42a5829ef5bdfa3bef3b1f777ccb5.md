head of the list of goals actually do unify—the caller of resolution is expected to verify this before making the call.

Suppose there is a list of goals p(X), s(X) ] and a rule p(f(Y)) :- q(Y), r(Y) . Resolution should be used to get a new list of goals. This call,

```
resolution([p(f(Y)), q(Y), r(Y)], [p(X), a(X)])
```

unifies the head of the clause, p(f(Y)) , with the first goal in the list, p(X). The unifier is the substitution {X <- f(Y)}. It then forms a new goal list by concatenating the conditions of the rule with the tail of the goal list, and it applies the substitution to each term in the list. The resulting term list is [q(Y), r(Y), s(f(Y))].

# ## The Prolog Interpreter

The resolution step is used by the Prolog interpreter, which is implemented as a function named solve. This solve function takes one parameter named goals, which is a list of goal terms to be proved. Each time solve finds a way to prove the list of goal terms, by reducing it to an empty list, it calls a function named succeed to report its success. When it has done this as often as it can, it finishes (returning no value to its caller).

```
function solve(goals)
if goals is empty then succeed()
else for each clause c in the program, in order
    if head(c) does not unify with head(goals) then do nothing
    else solve(resolution(c, goals))
```

As you can see from this implementation, each call to solve with a non-empty list of goals looks at every clause in the program, in order, and does one of two things with it. If the head of the clause does not unify with the first goal term, nothing happens for that clause. Otherwise, a new list of goals is formed by resolution, and solve calls itself recursively to solve the new list of goals.

Let's examine the behavior of this procedure on the previous program:

+   1. p(f(Y)) :- q(Y), r(Y).
+   2. q(g(Z)).
+   3. q(h(Z)).
+   4. r(h(a)).

3. Prolog language systems are not the only programs that use resolution. Many resolution-based theorem-proving systems have been implemented. Prolog applies resolution in a way that always chooses the first item of the list of goal terms to operate on, and treats that list as a stack. This is only one of many possible orderings for resolution. Different resolution orders lead to inference techniques of different efficiency and power.