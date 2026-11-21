Two terms that unify might have more than one unifier. For example, the terms parent (X, Y) and parent (fred, Y) unify. One unifier is σ1 = [X→fred], and another is σ2 = [X→fred, Y→mary]. The unifier σ2 does just enough substitution to make the terms unify, converting them both to the term parent (fred, Y), which is a common instance of both original terms. The unifier σ2 does more substitution than necessary, converting them both to the common instance parent (fred, mary).

Which one is preferred? The Prolog language system wants to bind variables only when necessary to prove the query, so it chooses unifiers like σ1, that do just enough substitution to make the terms unify. Such unifiers are called MGUs—most general unifiers. To define an MGU more formally, let us say that a term x1 is more general than a term x2 if x2 is an instance of x1, but x1 is not an instance of x2. So, for example, parent (fred, Y) is more general than parent (fred, mary). Then a unifier σ1 of two terms t1 and tj is an MGU if there is no other unifier σ2 such that σ2(ti) is more general than σ1(ti).

Can there be more than one MGU for a given pair of terms? Well, yes, though the differences are slight. Continuing with the previous example, the terms parent (X, Y) and parent (fred, Y) also have the unifier σ3 = [X→fred, Y→2]. This unifier converts both terms to the common instance parent (fred, Z). This is no less general than the result of the unifier σ1 = [X→fred], which was parent (fred, Y). In fact, the two results are identical except for the names of variables. This always turns out to be the case for MGUs: all MGUs for a pair of terms are identical except for the way they rename variables.³

Unification is a critical utility for Prolog programs.

+   Where other languages have parameter-passing mechanisms, Prolog has unification. In the goal reverse ( [1, 2, 3] | X), unification is how the list [1, 2, 3] is passed to the reverse predicate and how the result list [3, 2, 1] is bound to the variable X.

+   Where other languages have assignment, Prolog has unification. The goal X=0 uses unification to bind X to 0.

+   Where other languages have data constructors, Prolog has unification. The goal X= [1, [2, 3]] uses unification to bind X to the newly constructed list [1, 2, 3].

+   Where other languages have data selectors, Prolog has unification. The goal [1, 2, 3] .= [X, Y] uses unification to bind X to 1 and Y to the list [2, 3].

2. People sometimes refer to the MGU of two terms, as if it were unique, but with the understanding that there is actually a whole family of MGUs that differ only in the names of variables.