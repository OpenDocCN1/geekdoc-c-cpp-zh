
![](img/9006e3c672726689767509b65c889202_219_0.png)

Figure 4.2 Decoration of a parse tree for (1 + 3) * 2, using the attribute grammar of Figure 4.1. The val attributes of symbols are shown in boxes. Curving arrows show the attribute flow, which is strictly upward in this case. Each box holds the output of a single semantic rule; the arrow(s) entering the box indicate the input(s) to the rule. At the second level of the tree, for example, the two arrows pointing into the box with the 8 represent application of the rule T.val = product(T1.val, F.val).

## 4.3 Evaluating Attributes

### EXAMPLE 4.6 Decoration of a parse tree

The process of evaluating attributes is called annotation or decoration of the parse tree. Figure 4.2 shows how to decorate the parse tree for the expression (1 + 3) * 2, using the AG of Figure 4.1. Once decoration is complete, the value of the overall expression can be found in the val attribute of the root of the tree.

### Synthesized Attributes

The attribute grammar of Figure 4.1 is very simple. Each symbol has at most one attribute (the punctuation marks have none). Moreover, they are all so-called synthesized attributes: their values are calculated (synthesized) only in productions in which their symbol appears on the left-hand side. For annotated parse trees like the one in Figure 4.2, this means that the attribute flow—the pattern in which information moves from node to node—is entirely bottom-up.

An attribute grammar in which all attributes are synthesized is said to be S-attributed. The arguments to semantic functions in an S-attributed grammar are always attributes of symbols on the right-hand side of the current production, and the return value is always placed into an attribute of the left-hand side of the production. Tokens (terminals) often have intrinsic properties (e.g., the character-string representation of an identifier or the value of a numeric constant); in a compiler these are synthesized attributes initialized by the scanner.

### Inherited Attributes

In general, we can imagine (and will in fact have need of) attributes whose values are calculated when their symbol is on the right-hand side of the current production. Such attributes are said to be inherited. They allow contextual information to flow into a symbol from above or from the side, so that the rules of production can be enforced in different ways (or generate different values) depending on surrounding context. Symbol table information is commonly passed from symbol to symbol by means of inherited attributes. Inherited attributes of the root of the parse tree can also be used to represent the external environment (characteristics of the target machine, command-line arguments to the compiler, etc.).

### EXAMPLE 4.7 Top-down CFG and parse tree for subtraction

```
expr -> const expr.tail
expr.tail -> - const expr.tail | ε
```

For the expression 9 - 4 - 3, we obtain the following parse tree:

![](img/9006e3c672726689767509b65c889202_220_0.png)

If we want to create an attribute grammar that accumulates the value of the overall expression into the root of the tree, we have a problem: because subtraction is left associative, we cannot summarize the right subtree of the root with a single numeric value. If we want to decorate the tree bottom-up, with an S-attributed grammar, we must be prepared to describe an arbitrary number of right operands in the attributes of the top-most expr.tail node (see Exercise 4.4). This is indeed possible, but it defeats the purpose of the formalism: in effect, it requires us to embed the entire tree into the attributes of a single node, and do all the real work inside a single semantic function.

### EXAMPLE 4.8 Decoration with left-to-right attribute flow

If, however, we are allowed to pass attribute values not only bottom-up but also left-to-right in the tree, then we can pass the 9 into the top-most expr_tail node, where it can be combined (in proper left-associative fashion) with the 4. The resulting 5 can then be passed into the middle expr_tail node, combined with the 3 to make 2, and then passed upward to the root:

![](img/9006e3c672726689767509b65c889202_221_0.png)

### EXAMPLE 4.9 Top-down AG for subtraction

To effect this style of decoration, we need the following attribute rules:

```
expr → const expr_tail
  expr.tail.st := const.val
  expr.val := expr.tail.val
expr_tail → - const expr_tail
  expr_tail.st := expr.tail.st - const.val
  expr_tail.val := expr.tail.val
expr_tail → ε
  expr.tail.val := expr.tail.st
```

In each of the first two productions, the first rule serves to copy the left context (value of the expression so far) into a “subtotal” (st) attribute; the second rule copies the final value from the right-most leaf back up to the root. In the expr_tail nodes of the picture in Example 4.8, the left box holds the st attribute; the right holds val.

### EXAMPLE 4.10 Top-down AG for constant expressions

We can flesh out the grammar fragment of Example 4.7 to produce a more complete expression grammar, as shown (with shorter symbol names) in Figure 4.3. The underlying CFG for this grammar accepts the same language as the one in Figure 4.1, but where that one was SLR(1), this one is LL(1). Attribute flow for a parse of (1 + 3) * 2, using the LL(1) grammar, appears in Figure 4.4. As in the grammar fragment of Example 4.9, the value of the left operand of each operator is carried into the TT and FT productions by the st (subtotal) attribute. The relative complexity of the attribute flow arises from the fact that operators are left associative, but the grammar cannot be left recursive: the left and right operands of a given operator are thus found in separate productions. Grammars to perform

```
1. E → TT'
   TT.st := T.val
   E.val := TT.val
2. TT'_1 → * TT_2
   TT_1.st := TT_2.st + T.val
   TT_1.val := TT_2.val
3. TT'_1 → - TT_2
   TT_1.st := TT_1.st - T.val
   TT_1.val := TT_2.val
4. TT → ε
   TT.val := TT.st
5. T → FT'
   FT.st := E.val
   T.val := FT.val
6. FT'_1 → * FT_2
   FT_1.st := FT_1.st × F.val
   FT_1.val := FT_2.val
7. FT'_1 → / FT_2
   FT_1.st := FT_1.st ÷ F.val
   FT_1.val := FT_2.val
8. FT → ε
   FT.val := FT.st
9. F_1 → - F_2
   F_1.val := - F_2.val
10. F → ( E )
    F.val := E.val
11. F → const
    F.val := const.val
```

Figure 4.3 An attribute grammar for constant expressions based on an LL(1) CFG. In this grammar several productions have two semantic rules.

semantic analysis for practical languages generally require some non-S-attributed flow.

### Attribute Flow

Just as a context-free grammar does not specify how it should be parsed, an attribute grammar does not specify the order in which attribute rules should be invoked. Put another way, both notations are declarative: they define a set of valid trees, but they don't say how to build or decorate them. Among other things, this means that the order in which attribute rules are listed for a given production is immaterial; attribute flow may require them to execute in any order. If, as in Figure 4.3, we were to reverse the order in which the rules appear in productions 1, 2, 3, 5, 6, and/or 7 (listing the rule for symbol.val first), it would be a purely cosmetic change; the grammar would not be altered. We say an attribute grammar is well defined if its rules determine a unique set of values for the attributes of every possible parse tree. An attribute grammar is noncircular if it never leads to a parse tree in which there are cycles in the attribute flow graph—that is, if no attribute, in any parse tree, ever depends (transitively)
