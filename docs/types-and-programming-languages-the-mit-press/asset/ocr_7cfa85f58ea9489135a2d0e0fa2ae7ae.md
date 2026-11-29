```
| TmPack(fi,ty1,t2,tyT) ->
    (match tyT with
    TySome(tyY,tyT2) ->
    let tyU = typeof ctx t2 in
    let tyU' = typeSubstTop tyT1 tyT2 in
    if (ty) = tyU ty' then tyT
    else error fi "doesn't match declared type"
    | _ -> error fi "existential type expected")
```

```
| TmUnpack(fi,tyX,x,t1,t2) ->
let tyT1 = typeof ctx t1 in
(match tyT1 with
TySome(tyY,tyT11) ->
let ctx' = addbinding ctx tyX TyVarBind in
let ctx' = addbinding ctx' x (VarBind tyT11) in
let tyT2 = typeof ctx' t2 in
typeShift (-2) tyT2
| _ -> error fi "existential type expected")
```

The most interesting new clause is the one for TmUnpack. It involves the following steps: (1) We check the subexpression t1 and ensure that it has an existential type {∃X.T11}. (2) We extend the context Γ with a type-variable binding X and a term-variable binding x:T11, and check that t2 has some type T2. (3) We shift the indices of free variables in T2 down by two, so that it makes sense with respect to the original Γ. (4) We return the resulting type as the type of the whole let ... in ... expression.

Clearly, if X occurs free in T2, then the shift in step (3) will yield a nonsensical type containing free variables with negative indices; typechecking must fail at this point. We can ensure this by redefining typeShiftAbove so that it notices when it is about to construct a type variable with a negative index and signals an error instead of returning nonsense.

```
let typeShiftAbove d c tyT =
tymap
(fun c n n -> if x>=c then
if x<d0 then err "Scoping error!"
else TyVar(x+d,n+d)
else TyVar(x,n,d))
```

This check will report a scoping error whenever the type that we calculate for the body t2 of an existential elimination expression let {X,x}=t1 in t2 contains the bound type variable X.

```
let {X,x}={*Nat,0} as {∃X,X} in x;
```

+   ▶ Error: Scoping error!