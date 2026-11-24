```
E -> TT
   TT.st := T.ptr
   E.ptr := TT.ptr

TT1 -> TT TT2
   TT2.st := make.bin.op("+", TT1.st, T.ptr)
   TT1.ptr := TT2.ptr

TT -> TT2
   - TT TT2
   TT2.st := make.bin.op("-", TT1.st, T.ptr)
   TT1.ptr := TT2.ptr

TT -> epsilon
   T.ptr := TT.st

T -> FT
   FT.st := F.ptr
   T.ptr := FT.ptr

FT1 -> FT FT2
   * FT FT2
   FT2.st := make.bin.op("*", FT1.st, F.ptr)
   FT1.ptr := FT2.ptr

FT1 -> FT FT2
   / FT FT2
   FT2.st := make.bin.op("/", FT1.st, F.ptr)
   FT1.ptr := FT2.ptr

FT -> epsilon
   F.ptr := FT.st

F1 -> F2
   F1.ptr := make.un.op("-", F2.ptr)

F -> ( E )
   F.ptr := E.ptr

F -> const
   F.ptr := make.leaf(const.val)
```

![](bbox=[0.28, 0.64, 0.9, 0.7])

+   9. What does it mean for an attribute grammar to be S-attributed? L-attributed? Noncircular? What is the significance of these grammar classes?

# 4.4 Action Routines

Just as there are automatic tools that will construct a parser for a given context-free grammar, there are automatic tools that will construct a semantic analyzer (attribute evaluator) for a given attribute grammar. Attribute evaluator gen-