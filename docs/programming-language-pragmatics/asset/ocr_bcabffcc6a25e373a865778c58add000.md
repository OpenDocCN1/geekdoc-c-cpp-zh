any grammar to make this the case.). We can represent our location—more specifically, the location represented by the top of the parse stack—with a • in the right-hand side of the production:

```
program → • stmt_list $$
```

When augmented with a •, a production is called an LR item. Since the • in this item is immediately in front of a nonterminal—namely stmt_list—we may be about to see the yield of that nonterminal coming up on the input. This possibility implies that we may be at the beginning of some production with stmt_list on the left-hand side:

```
program → • stmt_list $$
stmt_list → • stmt_list stmt
stmt_list → • stmt
```

And, since stmt is a nonterminal, we may also be at the beginning of any production whose left-hand side is stmt:

```
program → • stmt_list $$
stmt_list → • stmt_list stmt
stmt_list → • stmt
stmt → • id := expr
stmt → • read id
stmt → • write expr
```

Since all of these last productions begin with a terminal, no additional items need to be added to our list. The original item (program → • stmt_list $$) is called the basis of the list. The additional items are its closure. The list represents the initial state of the parser. As we shift and reduce, the set of items will change, always indicating which productions may be the right one to use next in the derivation of the input string. If we reach a state in which some item has the • at the end of the right-hand side, we can reduce by that production. Otherwise, as at the end of the current situation, we must shift. Note that if we need to shift, but the incoming token cannot follow the • in any item of the current state, then a syntax error has occurred. We will consider error recovery in more detail in Section C-2.3.5.

Our upcoming token is a read. Once we shift it onto the stack, we know we are in the following state:

```
stmt → read • id
```

This state has a single basis item and an empty closure—the • precedes a terminal. After shifting the •, we have

```
stmt → read id •
```