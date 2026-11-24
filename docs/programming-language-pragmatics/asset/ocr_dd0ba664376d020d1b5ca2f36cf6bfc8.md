+   1. \( E \longrightarrow TT' \)
+      TT.st := Tval
+      E.val := TT.val
+   
+   2. \( TT'_1 \longrightarrow * TT_2 \)
+      - \( TT_1.st := TT_2.st + Tval \)
+      TT1.val := TT2.val
+   
+   3. \( TT'_1 \longrightarrow - TT_2 \)
+      - \( TT_1.st := TT_1.st - Tval \)
+      TT1.val := TT2.val
+   
+   4. \( TT \longrightarrow \epsilon \)
+      TTval := TT.st
+   
+   5. \( T \longrightarrow FT' \)
+      FT.st := Eval
+      Tval := FT.val
+   
+   6. \( FT'_1 \longrightarrow * FT_2 \)
+      - \( FT_1.st := FT_1.st \times Fval \)
+      FT1.val := FT2.val
+   
+   7. \( FT'_1 \longrightarrow / FT_2 \)
+      - \( FT_1.st := FT_1.st \div Fval \)
+      FT1.val := FT2.val
+   
+   8. \( FT \longrightarrow \epsilon \)
+      FTval := FT.st
+   
+   9. \( F_1 \longrightarrow - F_i \)
+      F1.val := - F2.val
+   
+   10. \( F \longrightarrow ( E ) \)
+      Fval := E.val
+   
+   11. \( F \longrightarrow const \)
+      Fval := const.val

Figure 4.3 An attribute grammar for constant expressions based on an LL(1) CFG. In this grammar several productions have two semantic rules.

semantic analysis for practical languages generally require some non-S-attributed flow.

# Attribute Flow

Just as a context-free grammar does not specify how it should be parsed, an attribute grammar does not specify the order in which attribute rules should be invoked. Put another way, both notations are declarative: they define a set of valid trees, but they don't say how to build or decorate them. Among other things, this means that the order in which attribute rules are listed for a given production is immaterial; attribute flow may require them to execute in any order. If, as in Figure 4.3, we were to reverse the order in which the rules appear in productions 1, 2, 3, 5, 6, and/or 7 (listing the rule for symbol.val first), it would be a purely cosmetic change; the grammar would not be altered. We say an attribute grammar is well defined if its rules determine a unique set of values for the attributes of every possible parse tree. An attribute grammar is noncircular if it never leads to a parse tree in which there are cycles in the attribute flow graph—that is, if no attribute, in any parse tree, ever depends (transitively)