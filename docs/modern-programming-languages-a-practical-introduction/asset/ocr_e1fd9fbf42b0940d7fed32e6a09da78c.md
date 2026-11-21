This shows that there are four solutions to `subseq(_, [1, 2])`, but it does not say what they are. To collect all the provable instances of the goal, have the first and second parameters to `findall` be the same:

```
?- findall(subseq(X, [1, 2]), subseq(X, [1, 2]), L).
L = [subseq([1, 2], [1, 2]), subseq([1], [1, 2]),
     subseq([2], [1, 2]), subseq([], [1, 2])].
```

To collect all the Xs such that `subseq(X, [1, 2])` can be proved—that is, to collect all the subsequences of `[1, 2]`—have the first parameter to `findall` be just the one variable from the goal term:

```
?- findall(X, subseq(X, [1, 2]), L).
L = [[1, 2], [1], [2], []].
```

That is perhaps the most common way of using `findall`: the first parameter is a variable, the second parameter is a goal containing that variable, and the final parameter collects a list of all the instantiations of that variable encountered in successful proofs of the goal.

Now back to the knapsack problem. The strategy will be to collect all the legal knapsack arrangements (those within the capacity of the knapsack) in a list by using `findall`, then to select the one with the greatest number of calories. First, a predicate must be defined that says what a legal knapsack is: a subsequence of the pantry, within the knapsack capacity.

```
/* legalKnapsack(Pantry, Capacity, Knapsack) takes a list
Pantry of food terms and a positive number Capacity.
We unify Knapsack with a subsequence of Pantry whose
total weight is =< Capacity.
*/
legalKnapsack(Pantry, Capacity, Knapsack) :-
    subseq(Knapsack, Pantry),
    weight(Knapsack, W),
    W =< Capacity.
```

Next there has to be a way to find the entry in a list of knapsacks that has the maximum total number of calories. Here is a predicate `maxCalories` that uses a helper predicate `maxC` to find the element using tail calls: