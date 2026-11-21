# Examples

With numeric evaluation and numeric comparisons, you can write some numeric predicates in Prolog. Here, for example, is an implementation of the predefined length predicate:

```
mylength([], 0).
mylength([_|Tail], Len) :-
    mylength(Tail, TailLen),
    Len is TailLen + 1.
```

(This actually does not work exactly like the predefined length predicate in cases where the first parameter is not fully instantiated. But it is close.) Here it is at work:

```
?- mylength([1, 2, 3, 4, 5], X).
X = 5.
```

```
?- mylength([a,b,c], X).
X = 3.
```

```
?- mylength(X, 3).
X = [_G266, _G269, _G272].
```

What would happen if = were used in place of is in the mylength predicate? It would not evaluate the length of the list, but instead would build an expression for the length of the list.

```
?- mylength([1, 2, 3, 4, 5], X).
X = 0+1+1+1+1+1.
```

That is clearly not what a length predicate should do!

The next example computes the sum of a list of numbers. This is similar to the mylength predicate:

```
sum([], 0).
sum([Head|Tail], X) :-
    sum(Tail, TailSum),
    X is Head + TailSum.
```

Here is the sum predicate in action:

```
?- sum([1, 2, 3], X).
X = 6.
```

```
?- sum([1, 2, .5, 3], X).
X = 6.5.
```