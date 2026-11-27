```
| inr b => test b then 1 else 0
```

More formally...

# Syntax:

```
t ::=
  | ...                                      (other terms same as before)
  | inl T t                                  tagging (left)
  | inr T t                                  tagging (right)
  | case t of                                case
    inl x => t
    | inr x => t
```

```
v ::=
  | ...
  | inl T v                                  tagged value (left)
  | inr T v                                  tagged value (right)
```

```
T ::=
  | ...
  | T + T                                    sum type
```

# Reduction:

```
                                  t1 --> t1'
                                  ---------------- (ST_Inl)
                                  inl T2 t1 --> inl T2 t1'

                                  t2 --> t2'
                                  ---------------- (ST_Inr)
                                  inr T1 t2 --> inr T1 t2'

                                  t0 --> t0'
                                  ---------------------------------------- (ST_Case)
                                  case t0 of inl x1 t1 | inr x2 t2 -->
                                  case t0' of inl x1 t1 | inr x2 t2

                                  case (inl T2 v1) of inl x1 t1 | inr x2 t2
                                  ---------------------------------------- (ST_CaseInl)
                                  --> [x1:=v1]t1

                                  case (inr T1 v2) of inl x1 t1 | inr x2 t2
                                  ---------------------------------------- (ST_CaseInr)
                                  --> [x2:=v1]t2
```

# Typing:

```
                  Gamma   t1   T1
                  ----------------- (T_Inl)
                  Gamma   inl T2 t1   T1 + T2

                  Gamma   t2   T2
```