```
E -> T { TTst := Tptr } TT { E.ptr := TT.ptr }
TT1 -> + T { TT1.st := make.bin.op("+", TT1.st, Tptr) } TT2 { TT1.ptr := TT2.ptr }
TT1 -> - T { TT1.st := make.bin.op("-", TT1.st, Tptr) } TT2 { TT1.ptr := TT2.ptr }
TT -> epsilon { TTptr := TT1.st }
T -> F { TTst := Fptr } FT { Tptr := FT.ptr }
FT1 -> * F { FT1.st := make.bin.op("*", FT1.st, Fptr) } FT2 { FT1.ptr := FT2.ptr }
FT1 -> / F { FT1.st := make.bin.op("/", FT1.st, Fptr) } FT2 { FT1.ptr := FT2.ptr }
FT -> epsilon { FTptr := FT1.st }
F -> - F { Fptr := make.un.op("-", F.ptr) }
F -> ( E ) { Fptr := E.ptr }
F -> const { Fptr := makeLeaf(const ptr) }
```

![](bbox=[0.27, 0.345, 0.75, 0.365])

```
procedure term.tail(lhs: tree_node_ptr)
    case input.token of
    '+', '-':
        op : string := add.op()
        return term.tail(make.bin.op(lhs, term()))
    -- term() is a recursive call with no arguments
    ), id, read, write, $:
        return lhs  -- epsilon production
    otherwise parse.error
```

![](bbox=[0.27, 0.555, 0.9, 0.585])

**EXAMPLE 4.13**
Recursive descent and action routines

As in ordinary parsing, there is a strong analogy between recursive descent and table-driven parsing with action routines. Figure 4.10 shows the term.tail routine from Figure 2.17, modified to do its part in constructing a syntax tree. The behavior of this routine mirrors that of productions 2 through 4 in Figure 4.9. The routine accepts as a parameter a pointer to the syntax tree fragment contained in the attribute TT1. Then, given an upcoming + or - symbol on the input, it (1) calls add.op to parse that symbol (returning a character string representation); (2) calls term to parse the attribute grammar’s T; (3) calls make.bin.op to create a new tree node; (4) passes that node to term.tail, which parses the attribute grammar’s TT2; and (5) returns the result.

# Bottom-Up Evaluation

In an LR parser generator, one cannot in general embed action routines at arbitrary places in a right-hand side, since the parser does not in general know what production it is in until it has seen all or most of the yield. LR parser generators therefore permit action routines only in the portion (suffix) of the right-hand