Since the preceding examples all have the same output, it might not be clear when to use Map, Table, For or While. That is one of the great benefits of having Mathematica at your disposal: use the approach that fits your needs.

Another command that is sometimes used for looping is Nest. The Nest command is used to return the result of applying a single function or operation to an expression multiple times.

```
f[x_] := x + 1
Nest[f, 1, 5]

6
```

The difference between Nest and the other commands discussed in this chapter is significant. Rather than sending successive elements in a list through a loop for calculation, Nest applies the same function to an expression over and over again with a single invocation. For example, to calculate the result of investing $10,000 in an annual CD that gives 2% interest, and reinvesting the result in the same CD, Nest proves invaluable.

```
f[x_] := x * 1.02
Nest[f, 10 000, 10]

12 189.9
```

Nest can also be used with lists, allowing the same series of repeated evaluations to be applied to multiple datasets.

```
Nest[f, {500, 10 000, 250 000}, 10]

{609.497, 12 189.9, 304 749.}
```

A matching command, NestList, can be used to see all the intermediate values for the calculations.

```
NestList[f, 10 000, 10]

{10000, 10200., 10404., 10612.1, 10824.3,
11040.8, 11261.6, 11486.9, 11716.6, 11950.9, 12 189.9}
```