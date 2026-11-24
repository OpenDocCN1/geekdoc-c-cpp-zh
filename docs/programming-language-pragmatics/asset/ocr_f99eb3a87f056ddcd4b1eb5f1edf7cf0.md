![](bbox=[0.1, 0.1, 0.9, 0.56])

Figure 2.18 Parse tree for the sum-and-average program of Example 2.24, using the grammar of Figure 2.16.

side of the production, when recursively expanded, may yield a string beginning with X, or (2) the right-hand side may yield nothing (i.e., it is ε, or a string of nonterminals that may recursively yield ε), and X may begin the yield of what comes next. We will formalize this notion of prediction in Section 2.3.3, using sets called FIRST and FOLLOW, and show how to derive them automatically from an LL(1) CFG.

# CHECK YOUR UNDERSTANDING

+   20. What is the inherent “big-O” complexity of parsing? What is the complexity of parsers used in real compilers?

+   21. Summarize the difference between LL and LR parsing. Which one of them is also called “bottom-up”? “Top-down”? Which one is also called “predictive”? “Shift-reduce”? What do “LL” and “LR” stand for?