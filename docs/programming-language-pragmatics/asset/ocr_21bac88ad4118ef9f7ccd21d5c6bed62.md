+   6.20 Write code for the tree_iter type (struct) and the ti_create, ti_done, ti_next, ti_val, and ti_delete functions employed in Example 6.73.

+   6.21 Write, in C#, Python, or Ruby, an iterator that yields
+   (a) all permutations of the integers 1..n
+   (b) all combinations of k integers from the range 1..n (0 <= k <= n).
+   You may represent your permutations and combinations using either a list or an array.

Use arrays to construct a program that outputs (in some order) all structurally distinct binary trees of n nodes. Two trees are considered structurally distinct if they have different numbers of nodes or if their left or right subtrees are structurally distinct. There are, for example, five structurally distinct trees of three nodes:

![](bbox=[0.35, 0.35, 0.75, 0.43])

These are most easily output in “dotted parenthesized form”:

```
(((.) .))
((..) .))
(.((.) .))
(.(. .)))
((. (.)))
```

(Hint: Think recursively! If you need help, see Section 2.2 of the text by Finkel [Fin96].)

+   6.23 Build true iterators in Java using threads. (This requires knowledge of material in Chapter 13.) Make your solution as clean and as general as possible. In particular, you should provide the standard Iterator or Enumerable interface, for use with extended for loops, but a programmer should not have to write these. Instead, he or she should write a class with an Iterator method, which should in turn be able to call a Yield method, which you should also provide. Evaluate the cost of your solution. How much more expensive is it than standard Java iterator objects?

+   6.24 In an expression-oriented language such as Algol 68 or Lisp, a while loop (a do loop in Lisp) has a value as an expression. How do you think this value should be determined? (How is it determined in Algol 68 and Lisp?) Is the value a useless artifact of expression orientation, or are there reasonable programs in which it might actually be used? What do you think should happen if the condition on the loop is such that the body is never executed?

+   6.25 Consider a mid-test loop, here written in C, that looks for blank lines in its input: