
That takes too long, of course. As it is asked for more solutions, it first enumerates all 64 legal placements for one queen, then starts on the legal placements for two queens, and so on. A query like this makes it concentrate right away on solutions for eight queens:

```
?- X = [_,_,_,_,_,_,_,_], legal(X).
X = [8/4, 7/2, 6/7, 5/3, 4/6, 3/8, 2/5, 1/1] .
```

The Prolog system has found the eight-queens configuration shown below:

![](img/59c71329d91531d37012d04b9ebf1704_507_0.png)

Although the program finds a solution, let's look at some ways to improve it. It is rather slow—on the author's machine it takes about five seconds to find a solution. Also, if you ask for more solutions, subsequent answers will be trivial permutations of the first:

```
?- X = [_,_,_,_,_,_,_,_], legal(X).
X = [8/4, 7/2, 6/7, 5/3, 4/6, 3/8, 2/5, 1/1] ;
X = [1/2, 8/4, 6/7, 3/1, 5/3, 4/6, 3/8, 2/5, 1/1] ;
X = [8/4, 6/7, 7/2, 5/3, 4/6, 3/8, 2/5, 1/1] ;
X = [6/7, 8/4, 7/2, 5/3, 4/6, 3/8, 2/5, 1/1] ;
```

These first four are all really the same solution. They just list the first few queens in different orders.

An improvement that can be made, to help with the speed and the redundant answers, is to make a more specific query. There are eight queens and eight columns, so there must be one queen in each column. Thus every solution can be written in a fixed order, like this:

```
X = [1/_ ,2/_ ,3/_ ,4/_ ,5/_ ,6/_ ,7/_ ,8/_ ]
```

Starting with a query term of that form will be more efficient since it will significantly reduce the number of different configurations explored. By the same token, it will force the system to find answers that really are distinct. So let's use this predicate to start the search:

```
/*
eightqueens(X) succeeds if X is a legal
placement of eight queens, listed in order
of their X coordinates.
*/
/*
eightqueens(X) :-
X = [1/_ ,2/_ ,3/_ ,4/_ ,5/_ ,6/_ ,7/_ ,8/_ ],
legal(X).
```

Since the query has already forced all the X coordinates to be in range and distinct, the other two predicates can be optimized a little, by commenting out unnecessary conditions:

```
nocheck(_, []).
nocheck(X/Y, [X1/Y1 | Rest]) :-
% X \= X1, assume the Xs are distinct
Y \= Y1,
abs(Y1-Y) \= abs(X1-X),
nocheck(X/Y, Rest).

legal([]).
legal([X/Y | Rest]) :-
legal(Rest).
% member(X, [1,2,3,4,5,6,7,8]), assume X in range
member(Y, [1,2,3,4,5,6,7,8]),
nocheck(X/Y, Rest).
```

This new program finds a solution much faster (without perceptible delay on the author's machine) and also quickly finds additional distinct solutions:

```
?- eightqueens(X).
X = [1/4, 2/2, 3/7, 4/3, 5/6, 6/8, 7/5, 8/1] ;
X = [1/5, 2/2, 3/4, 4/7, 5/5, 6/8, 7/6, 8/1] ;
```

To understand this solution a little better, let's try a few experiments. You might have wondered, for example, about that apparently inefficient test the legal predicate makes for legal Y coordinates: member(Y, [1, 2, 3, 4, 5, 6, 7, 8]). Would it not be more efficient to make the test numerically, like this:

```
legal([]).
legal([X/Y | Rest]) :-
    legal(Rest),
    % member(X, [1,2,3,4,5,6,7,8]), assume X in range
    =<Y, Y=<9, % was member(Y,[1,2,3,4,5,6,7,8]),
    nocheck(X/Y, Rest).
```

It would certainly be more efficient, but it would be less flexible. Using numeric comparisons would add the requirement that Y be already instantiated as a number. In fact, Y is not instantiated when legal is called. The modified version would just do this:

```
?- eightqueens(X).
ERROR: Arguments are not sufficiently instantiated
```

The original version used the condition member(Y, [1,2,3,4,5,6,7,8]) not just to test whether Y is a legal coordinate, but to instantiate Y as a legal coordinate. That is how the program generates Y coordinates for the proof-tree search.

Here is a related experiment: what happens if the conditions of legal are reordered like this?

```
legal([]).
legal([X/Y | Rest]) :-
    % member(X, [1,2,3,4,5,6,7,8]), assume X in range
    member(Y, [1,2,3,4,5,6,7,8]),
    nocheck(X/Y, Rest),
    legal(Rest). % formerly the first condition
```

It looks like a plausible thing to try. legal(Rest) will be an expensive call, and it makes sense to postpone it until after the two less expensive conditions have been passed. However, this is what happens with the modified version:

```
?- eightqueens(X).
ERROR: Arguments are not sufficiently instantiated
```

It is the same error again—and for much the same reason as before. The condition legal(Rest) serves not just to test whether Rest is a legal arrangement with one less queen, but to instantiate Rest as a legal arrangement with one less queen. The nocheck predicate will not work until after Rest is fully instantiated, so that the condition legal(Rest) cannot be moved to the end of the clause.

## 22.4 Conclusion—Farewell to Prolog

This chapter showed some predefined predicates for numeric computation in Prolog. It explored the techniques of problem space search with the knapsack problem and the eight-queens problem. This is the end of the introduction to Prolog.

Here is a list of some of the parts of Prolog that were skipped:

- Prolog includes some control predicates that make common programming patterns easier to express. For example, `->` gives a shorter way of writing if-then and if-then-else patterns, `+` gives a shorter way of writing negation-by-failure, and `;` gives a shorter way of writing a disjunction of goals.

- Exception handling—Prolog has predefined predicates `catch` and `throw` that implement exception handling, both for system-generated exceptions and for those explicitly thrown by the program. Like the cut, these are part of the procedural side of Prolog.

- APIs—The set of predefined predicates for ISO Prolog is fairly small. Most implementations of Prolog provide significant supersets. In addition, there are many public Prolog libraries: basic data structures, network and file I/O, graphical user interfaces, interfaces to other languages, object-oriented extensions, and so on.

The list of the parts skipped is not as long as it was for ML or Java, because Prolog is a small language with a simple syntax. As you have probably observed, that does not mean that it is a weak language—or an easy one to master. The most important thing about Prolog that was skipped is not really a part of the language at all. It is the collection of programming techniques that experienced Prolog programmers use. This syntactically simple language can express elegant solutions to some rather subtle programming problems, as the examples in this chapter were meant to suggest.

## Exercises

- Exercise 1 Define a predicate `max(X, Y, Z)` that takes numbers `X` and `Y` and unifies `Z` with the maximum of the two.

- Exercise 2 Define a predicate `maxlist(L, M)` that takes a list `L` of numbers and unifies `M` with the maximum number in the list. The predicate should fail if the list `L` is empty.

**Exercise 3** Define a predicate `ordered(L)` that succeeds if and only if the list of numbers `L` is in non-decreasing order—each element is less than or equal to the next.

**Exercise 4** Define a predicate `mergesort(In, Out)` that makes a sorted version of a list `In` of numbers and unifies that result with `Out`. Your predicate should use a merge-sort algorithm. SWI-Prolog has a predefined predicate called `sort`, and another called `msort`, that implement variations of the merge sort. Don't use those, but choose another name for yours. (*Hint:* An ML merge sort was presented in Chapter 7.)

**Exercise 5** Define a predicate `nqueens(N, X)` that takes an integer `N` and finds a solution `X` to the N-queens problem. The N-queens problem is like the eight-queens problem, but requires placing `N` queens on an `N`-by-`N` chess board. (*Hint:* Start with the eight-queens code from this chapter, which is also available on this book's Web site. Most of it can still be used on this more general problem.)

**Exercise 6** Define the predicate `subsetsum(L, Sum, SubL)` that takes a list `L` of numbers and a number `Sum` and unifies `SubL` with a subsequence of `L` such that the sum of the numbers in `SubL` is `Sum`. For example:

```
?- subsetsum([1,2,5,3,2],5,SubSet).
SubSet = [1,2,2] ;
SubSet = [2,3] ;
SubSet = [5] ;
SubSet = [3,2] ;
false.
```

Your predicate should assume that `L` and `Sum` are instantiated, and should succeed once for each subsequence of `L` that adds up to `Sum`.

**Exercise 7** The `maxCalories` predicate on page 483 is rather inefficient. In particular, its helper predicate `maxC` uses `calories` to compute the sum of the calories in a list of food terms—and sometimes does so twice for the same list of food terms. Rewrite `maxCalories` and `maxC` to make them more efficient—in particular, make sure you eliminate the redundant computations of `calories`.
