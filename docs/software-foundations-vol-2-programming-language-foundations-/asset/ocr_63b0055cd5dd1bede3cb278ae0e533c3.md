```
Gamma; ST (abs x T11 t12)      (Arrow T11 T12)
| T_App : T1 T2 Gamma ST t1 t2,
Gamma; ST t1 (Arrow T1 T2) |
Gamma; ST t2 T1 |
Gamma; ST (app t1 t2) T2
| T_Nat : Gamma ST n,
Gamma; ST (const n) Nat
| T_Succ : Gamma ST t1,
Gamma; ST t1 Nat |
Gamma; ST (scc t1) Nat
| T_Pred : Gamma ST t1,
Gamma; ST t1 Nat |
Gamma; ST (prd t1) Nat
| T_Mult : Gamma ST t1 t2,
Gamma; ST t1 Nat |
Gamma; ST t2 Nat |
Gamma; ST (mlt t1 t2) Nat
| T_If0 : Gamma ST t1 t2 t3 T,
Gamma; ST t1 Nat |
Gamma; ST t2 T |
Gamma; ST t3 T |
Gamma; ST (test0 t1 t2 t3) T
| T_Unit : Gamma ST,
Gamma; ST unit Unit
| T_Loc : Gamma ST l,
l < length ST |
Gamma; ST (loc l) (Ref (store_Tlookup l ST))
| T_Ref : Gamma ST t1 T1,
Gamma; ST t1 T1 |
Gamma; ST (ref t1) (Ref T1)
| T_Deref : Gamma ST t1 T11,
Gamma; ST t1 (Ref T11) |
Gamma; ST (deref t1) T11
| T_Assign : Gamma ST t1 t2 T11,
Gamma; ST t1 (Ref T11) |
Gamma; ST t2 T11 |
Gamma; ST (assign t1 t2) Unit
```

```
where "Gamma ;' ST ' ' t ' ' T" := (has_type Gamma ST t T).
```

```
Hint Constructors has_type.
```

Of course, these typing rules will accurately predict the results of reduction only if the concrete store used during reduction actually conforms to the store typing that we assume for purposes of typechecking. This proviso exactly parallels the situation with free variables in the basic STLC: