The pair [1 | [2 | 3]] is not a list. However, the first two elements 1 and 2 are in the same positions as list members, and thus the search list can find them as members, and element 3 is in a position that the membership rule cannot find and thus it returns “false.” We will discuss this in detail later when we discuss the definition of the membership rule, and the way the member rule executes.

# 5.5.2 Pair simplification rules

To reduce the complex appearances of nested pairs, Prolog allows us to apply the following pair simplification rule to simplify the notation of pairs:

+   A (vertical) bar and the left bracket to the right of the bar can be replaced by a comma, if the item to the right of the bar is a pair. After the left bracket is removed, the corresponding right bracket must be removed.

+   If a (vertical) bar is followed by an empty list, the bar and empty list can be removed.

We can apply these simplification rules to the pairs below by underlining the bars and the adjacent pairs or empty list:

```
[1 | 2] -> cannot be simplified
[1 | [2 | 3]] -> [1, 2 | 3]
[1 | [2 | [3 | []]]] -> [1, 2, 3]
[[2 | [8 | 7]] | [4 | 8]] -> [[2, 8 | 7], 4 | 8]]
[9 | [2 | [8 | [4 | [3 | 7]]]]] -> [9, 2, 8, 4, 3 | 7]
```

After replacement and removal, the simplified pairs are given in the list above. Prolog supports both the full notation and the simplified notation of pairs.

The pair representation and simplification rules are similar to those of Scheme. When reading this section, please compare and contrast with the Scheme pairs in Section 4.4.6. Table 5.3 lists a few examples of Scheme and Prolog pairs, and their full notations and simplified notations.

| Scheme pairs: full and simplified notations | | Prolog pairs: full and simplified notations | |
|---|---|---|---|
| (1 . 2) | (1 . 2) | [1 | 2] | [1 | 2] |
| (1 . (2 . 3)) | (1 2 . 3) | [1 | [2 | 3]] | [1, 2 | 3] |
| (1 . (2 . (3 . ()))) | (1 2 3) | [1 | [2 | [3 | []]]] | [1, 2, 3] |
| ((2 . (8 . 7)) . (4 . 8)) | ((2 8 . 7) 4 . 8) | [[2 | [8 | 7]] | [4 | 8]] | [[2, 8 | 7], 4 | 8]] |
| (9 . (2 . (8 . (4 . (3 . 7))))) | (9 2 8 4 3 . 7) | [9 | [2 | [8 | [4 | [3 | 7]]]]] | [9, 2, 8, 4, 3 | 7] |

# Table 5.3. Comparison between Scheme and Prolog pairs.

Representing a nonempty list as a pair [H | T] is very useful when writing recursive rules, where T is in most cases the argument to the size-(N–1) problem. It is also helpful when learning Prolog to reread the Scheme chapter on solving recursive problems. For example, when writing recursive rules to reverse a list, we can consider the following cases:

+   Define the size-n problem: reverse(L, RL), where L is the list to be reversed and RL will hold the result (i.e., the reversed list).

+   Define the stopping condition and its return value: If the list is empty (stopping condition), then the reversed list is an empty list (return value).