```
```ocaml
match T with
| ?P -> ?Q first [ app_arg t P v cont'
| app_assert t P cont
fail 3 ]
| _:Type, _
match type of v with
| Type first [ cont' (t v)
| app_evar t Type cont
fail 3 ]
| _ first [ app_evar t Type cont
| fail 3 ]
end
| _:?A,
let V := type of v in
match type of V with
| Prop first [ app_evar t A cont
| fail 3 ]
| _ first [ cont' (t v)
| app_evar t A cont
fail 3 ]
end
end
end
end
end
in
go t vs.
```
```

# newer version : support for typeclasses

```
```ocaml
Ltac app_typeclass t cont :=
let t' := constr:(t _) in
cont t'.
```
```

```
```ocaml
Ltac build_app_alls t final :=
let rec go t :=
match type of t with
| ?P -> ?Q app_assert t P go
| _:?A,
first [ app_evar t A go
| app_typeclass t go
| fail 3 ]
| _ final t
end in
go t.
```
```

```
```ocaml
Ltac build_app_hnts t vs final :=
let rec go vs :=
match vs with
| nil first [ final t | fail 1 ]
| (boxer ltac_wilds):: _ first [ build_app_alls t final | fail 1
]
| (boxer ?v)::?vs'
let cont t' := go t' vs in
let cont' t' := go t' vs' in
let T := type of t in
let T := eval hnf in T in
match v with
```
```