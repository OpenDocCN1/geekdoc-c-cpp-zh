```
?- K = [1,2],
   M = K,
   N = [1,2].
K = [1, 2],
M = [1, 2],
N = [1, 2].
```

![](bbox=[0.48, 0.15, 0.7, 0.3])

If the program now tried to unify the lists M and K (for example, by trying the goal M=K again), the Prolog language system might notice that they are bound to the same thing and immediately conclude that M=K is satisfied. But K=N is also true, even though K and N do not share structure. So it is not enough for the unifier to check for shared structure. In the absence of shared structure, it must unify the two lists element by element. In effect, the Prolog language system has to implement unification for lists pretty much the same way you would:

```
xequal1([], []).
xequal1([Head|Tail1], [Head|Tail2]) :-
xequal(Tail1, Tail2).
```

Again, the Prolog language system may be able to improve the speed of this; for example, by taking a shortcut if it finds shared structure. But in the worst case it must still unify each element of the first list with the corresponding element of the second list, until one or both of the lists are exhausted.

This is even worse than the computations that length and append must make. The length and append predicates have to visit the cons cells in the list, but they do not have to visit the list elements themselves. Computing the length of the list [1, 2, 3] takes exactly the same amount of time as computing the length of any other list of three elements, such as [1, 2, 3], [4, 5, 6], [7, 8, 9]]. But that is not the case for the equality comparison. The second rule for the xequal1 predicate has to unify the two list Head elements—and if those elements are lists, that means unifying all their elements, and so on. The whole structure of the two lists must be visited, not just the top level. That means that the worst-case time required for the unification is proportional to the total size (not just the length) of the shorter of the two lists.1

To summarize, here is the basic cost model for lists: