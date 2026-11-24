```
expr => expr + expr
  => expr + expr * expr
     (replace the second expr with expr * expr)
  => number + expr * expr
  ...
```

or the derivation:

```
expr => expr * expr
  => expr + expr * expr
     (replace the first expr with expr + expr)
  => number + expr * expr
  ...
```

These, in turn, lead to the two distinct parse trees shown in Figure 6.12. (Dashed lines in the remaining trees in this chapter indicate missing nodes in the parse trees that are irrelevant to the current discussion.) This derivation can also lead to the two distinct abstract syntax trees shown in Figure 6.13.

![](bbox=[0.24, 0.42, 0.76, 0.63])

![](bbox=[0.24, 0.65, 0.76, 0.81])

A grammar such as that in Figure 6.4, for which two distinct parse (or syntax) trees are possible for the same string, is **ambiguous**. Ambiguity can also be expressed directly in terms of derivations. Even though many derivations may in general correspond to the same parse tree, certain special derivations that are constructed in a special order can only correspond to unique parse trees. One kind of