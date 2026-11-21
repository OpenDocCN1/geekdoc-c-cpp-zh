```
?-
D = [2, 3],
| E = [1 | D],
| R = [F|G].
D = [2, 3],
E = [1, 2, 3],
F = 1,
G = [2, 3].
```

![](bbox=[0.48, 0.15, 0.7, 0.31])

The variable `D` is bound to the list `[2, 3]`, which is represented in memory by a list of cons cells, which is also the tail of the list `E`. The lists `D` and `G` are completely shared--not just equal, but represented by the same list of cons cells.

How do we know that Prolog represents lists this way? How do we know that it does not make a complete copy of the list `D` when satisfying the goal `E = [1 | D]`, so that `E` and `D` do not share any structure at all? This is a very important objection. The answer (for Prolog) is that we know only because of the costs of the operations. There is nothing in the language specification that says it uses the cons-cell representation. A Prolog program can test only whether two lists are equal; it has no direct way to tell the difference between lists that are copied and lists that share representations. Nevertheless, we can observe that a goal like `E = [1 | D]` is satisfied in a constant amount of time, using a constant amount of memory. It does not depend on the length of the list--so we know that the representation is not being recopied when a new element is consed onto the front of an old list. Similarly, extracting the head and tail of a list, as we did with the goal `E = [F|G]`, is observably a constant-time operation.

The `length` predicate, on the other hand, takes an amount of time that does depend on the length of the list. In fact, when `length` is used like a function (that is, when the first parameter is instantiated to a list and the second is not instantiated), it takes an amount of time proportional to the length of the list. As you can see from the representation, the length of a list is not recorded anywhere. There is no way to find the length of a list except to follow the trail of cons cells, counting how many steps it takes to reach the `[]` at the end. In effect, the Prolog system has to implement the `length` predicate in pretty much the same way ML would:

```
fun length nil = 0
| length (head :: tail) = 1 + length tail;
```

(You will see an implementation of this in Prolog in Chapter 22.) There are various things a Prolog language system can do to improve the speed of this computation,