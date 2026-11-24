and rule 10 can be written as:

```
reduce(plus(V,E),plus(V,E1)) :-
    integer(V), !, reduce(E,E1).
```

Rule 14 presents a problem. If we write it as given:

```
reduce(E,E2) :- reduce(E,E1), reduce(E1,E2).
```

then infinite recursive loops will result. Instead, we make a distinction between a single reduction step, which we call reduce as before, and multiple reductions, which we will call reduce_all. We then write rule 14 as two rules (the first is the stopping condition of the recursion):

```
reduce_all(V,V) :- integer(V), !.
reduce_all(E,E2) :- reduce(E,E1), reduce_all(E1,E2).
```

Now, if we want the final semantic value V of an expression E, we must write reduce_all(E,V).

Finally, consider how this program might be extended to environments and control. First, a pair <E | Env> or <L | Env> can be thought of as a configuration and written in Prolog as config(E,Env) or config(L,Env). Rule 15 can then be written as:

```
reduce(config(I,Env),config(V,Env)) :-
    atom(I), !, lookup(Env, I, V).
```

(atom(I) tests for a variable, and the lookup operation finds values in an environment). Rule 16 can be similarly written as:

```
reduce(config(assign(I,V),Env),Env1) :-
    integer(V), !, update(Env, value(I,V), Env1).
```

where update inserts the new value V for I into Env, yielding new environment Env1.

Any dictionary structure for which lookup and update can be defined can be used to represent an environment in this code. For example, the environment {n = -3, i = 3, fact = 1} can be represented as the list [value(n,23), value(i,3), value(fact,1)]. The remaining details are left to the reader.

# 12.3 Denotational Semantics

Denotational semantics use functions to describe the semantics of a programming language. A function describes semantics by associating semantic values to syntactically correct constructs. A simple example of such a function is a function that maps an integer arithmetic expression to its value, which we could call the Val function:

```
Val : Expression -> Integer
```

For example, Val(2 + 3 * 4) = 14 and Val((2 + 3) * 4) = 20. The domain of such a semantic function such as Val is a syntactic domain. In the case of Val, it is the set of all syntactically correct integer arithmetic expressions. The range of a semantic function is a semantic domain, which is a mathematical structure. In the case of Val, the set of integers is the semantic domain. Since Val maps the syntactic construct 2 + 3 * 4 to the semantic value 14, 2 + 3 * 4 is said to denote the value 14. This is the origin of the name denotational semantics.