```
append([], A, A).
append([H | T], A, [H | L]) :- append(T, A, L).
```

If we use write append(A, B, L), where L is instantiated but A and B are not, the interpreter will find an A and B for which the predicate is true. If backtracking forces it to return, the interpreter will look for another A and B; append will generate pairs on demand. (There is a strong analogy here to the generators of Icon, discussed in Section c6.5.4.) Thus, to enumerate the ways in which a list can be partitioned into pairs, we can follow a use of append with fail:

```
print_partitions(L) :- append(A, B, L),
    write(A), write(' '), write(B), nl,
    fail.
```

The nl predicate prints a newline character. The query print_partitions([a, b, c]) produces the following output:

```
[ a, b, c ]
[a] [b, c]
[a, b] [c]
[a, b, c] []
false.
```

If we don't want the overall predicate to fail, we can add a final rule:

```
print_partitions(_).
```

Assuming this rule appears last, it will succeed after the output has appeared, and the interpreter will finish with “true.”

# EXAMPLE 12.25 Looping with an unbounded generator

In some cases, we may have a generator that produces an unbounded sequence of values. The following, for example, generates all of the natural numbers:

```
natural(0).
natural(N) :- natural(M), N is M+1.
```

We can use this generator in conjunction with a “test-cut” combination to iterate over the first N numbers:

```
my_loop(N) :- natural(I),
    write(I), nl,    % loop body (nl prints a newline)
    I = N, !.
```

So long as I is less than N, the equality (unification) predicate will fail and backtracking will pursue another alternative for natural. If I = N succeeds, however, then the cut will be executed, committing us to the current (final) choice of I, and successfully terminating the loop.