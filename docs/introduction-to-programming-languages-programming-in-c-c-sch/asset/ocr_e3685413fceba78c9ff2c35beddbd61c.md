```
leastCalories(P, S, M, F, Weight, MinCalories) :-
caloriesByWeight(P, S, M, F, Weight, MinCalories),
not(moreCalories(Weight, MinCalories)).
% \+ moreCalories(Weight, MinCalories). This is an alternative to not().
```

In this rule, we calculate the calories of a given collection of food using caloriesByWeight(P, S, M, F, Weight, MinCalories). Then, use the next rule to make sure that the calculated calories is NOT more than any other collections. We use the not(X) rule to make sure that all the combinations will be checked. If not rule is not predefined in your programming environment, you can define your own rule.

```
not(X) :- X, !, fail. % Define not rule
not(_.).
```

Other uses of the not rule will be further discussed in Section 5.6.2.

The use of the "not" rule in Prolog can be problematic, as Prolog will try to prove that the proposition is not true. The only way to prove something is not true in Prolog is an exhaustive search of all possibilities and find no answer. It may take a long time. In the example above, however, searching all possibilities to find the minimum value is exactly what we want.

# 5.5.5 Quick sort

There exist many sorting algorithms, such as bubble sort, selection sort, merge sort, and quick sort. Quick sort is the fast sorting algorithm among all the sorting algorithms.

Assume the numbers to be sorted are in list List1 and the sorted list is List2. The idea of quick sort is to pick any element, for example, the first element, as the pivot value. Then, quick sort will put the numbers smaller than the pivot into a sublist L1, and put the numbers that are greater than or equal to the pivot into the list L2. We repeat the process for L1 and L2 until all the numbers are sorted.

Figure 5.4 illustrates the process of sorting people by their ages. First, we have all the people lined up in a row. We take the first (leftmost) person as the pivot. Then, all the people who are younger than the pivot person move to the left of that person, and all the people who are not younger than the pivot person move to the right of that person. Then, we recursively repeat the process for the left-side people and the right-side people until there are no more people in the sublists.

The Prolog rules that implement the quick sort process are given as follows:

```
qsort([], []). % empty list is already sorted
qsort([Pivot|Tail], Sorted) :- % Take first number as pivot
split(Pivot, Tail, L1, L2), % Call split/4 rule.
qsort(L1, Sorted1), % sort first part
qsort(L2, Sorted2), % sort second part
append(Sorted1, [Pivot|Sorted2], Sorted).
split(_, [], [], []). % stopping condition
split(Pivot, [X|T], [X|Le], Gt) :- % take first from Tail
X=<Pivot, split(Pivot, T, Le, Gt). % and put it into Le
split(Pivot, [X|T], Le, [X|Gt]) :- % take first from Tail
X > Pivot, split(Pivot, T, Le, Gt). % and put it into Gt
```