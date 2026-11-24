not suffice; when asked to look for an uninstantiated member, they find only the head of the list.

+   12.13 Use the clause predicate of Prolog to implement the call predicate (pretend that it isn't built in). You needn't implement all of the built-in predicates of Prolog; in particular, you may ignore the various imperative control-flow mechanisms and database manipulators. Extend your code by making the database an explicit argument to call, effectively producing a metacircular interpreter.

+   12.14 Use the clause predicate of Prolog to write a predicate call_bfs that attempts to satisfy goals breadth-first. (Hint: You will want to keep a queue of yet-to-be-pursued subgoals, each of which is represented by a stack that captures backtracking alternatives.)

+   12.15 Write a (list-based) insertion sort algorithm in Prolog. Here's what it looks like in C, using arrays:

```
```c
void insertion_sort(int A[], int N)
{
    int i, j, t;
    for (i = 1; i < N; i++) {
        t = A[i];
        for (j = i; j > 0; j--) {
            if (t >= A[j-1]) break;
            A[j] = A[j-1];
        }
        A[j] = t;
    }
}
```
```

+   12.16 Quicksort works well for large lists, but has higher overhead than insertion sort for short lists. Write a sort algorithm in Prolog that uses quicksort initially, but switches to insertion sort (as defined in the previous exercise) for sublists of 15 or fewer elements. (Hint: You can count the number of elements during the partition operation.)

+   12.17 Write a Prolog sorting routine that is guaranteed to take O(n log n) time in the worst case. (Hint: Try merge sort; a description can be found in almost any algorithms or data structures text.)

+   12.18 Consider the following interaction with a Prolog interpreter:

```
```prolog
?- Y = X, X = foo(X).
Y = foo(foo(foo(foo(foo(foo(foo(foo(foo(foo(foo(
    foo(foo(foo(foo(foo(foo(foo(foo(foo(foo(foo(
    foo(foo(foo(foo(foo(foo(foo(foo(foo(foo(foo(
    foo(foo(foo(foo(foo(foo(foo(foo(foo(foo(foo(
    foo(foo(foo(foo(foo(foo(foo(foo(foo(foo(foo(
    foo(foo(foo(foo(foo(foo(foo(foo(foo(...
```
```

What is going on here? Why does the interpreter fall into an infinite loop? Can you think of any circumstances (presumably not requiring output) in