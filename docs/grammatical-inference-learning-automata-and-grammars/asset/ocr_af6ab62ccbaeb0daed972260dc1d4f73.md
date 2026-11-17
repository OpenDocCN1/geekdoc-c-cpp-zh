# Algorithm 14.1: TABU.

```
Input: a sample S = (S+, S-), a fitness function v, an integer kmax, an initial NFA A
Output: an NFA
k <- 0;
T <- ∅;
A* <- A;
while k != kmax do
    build R, the set of admissible transitions that can be added or removed;
    select r in R \ T, such that the addition or deletion of r to or from A realises the
    maximum of v on S;
    add or delete r from A;
    if v(A) > v(A*) then A* <- A;
    TABU-UPDATE(T, r);
    k <- k + 1
end
return A*
```

# Algorithm 14.2: TABU-UPDATE(T, r).

```
Input: the Tabu list T, its maximal size m, the new element r
Output: T
If CARD(T) = m then delete its last element;
Add r as the first element of T ;
return T
```

have been proposed, one of which corresponds to using Tabu lists, or lists of operations that are forbidden, at least for a while.

# 14.3.1 What is Tabu search?

Tabu search also requires the definition of a search space, then the definition of some local operators to move around this space; each solution has neighbours and all these neighbours should be measured, the best (for a given fitness function) being kept for the next iteration. The idea is to iteratively try to find a neighbour of the current solution, that betters it. In order to avoid going through the same elements over and over, and getting out of a local optimum, a Tabu list of the last few moves is kept, and the algorithm chooses an element outside this list.

There is obviously an issue in reaching a local optimum for the fitness function. To get out of this situation (i.e. where all the neighbours are worse than the current solution) some sort of major change has to be made.