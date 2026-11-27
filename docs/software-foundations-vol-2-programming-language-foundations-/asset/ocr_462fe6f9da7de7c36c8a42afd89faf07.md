Next come a series of lemmas characterizing how msubst of closed terms distributes over substb and over each term form

```
Lemma subst_msubst: env x v t, closed v -> closed_env env ->
msubst env ([x:=v]t) = [x:=v](msubst (drop x env) t).
```

```
Lemma msubst_var: ss x, closed_env ss ->
msubst ss (var x) =
match lookup x ss with
| Some t => t
| None => var x
end.
```

```
Lemma msubst_abs: ss x T t,
msubst ss (abs X T t) = abs X T (msubst (drop x ss) t).
```

```
Lemma msubst_app : ss t1 t2, msubst ss (app t1 t2) = app (msubst ss
t1) (msubst ss t2).
```

You'll need similar functions for the other term constructors.

```
(* FILL IN HERE *)
```

# Properties of Multi-Extensions

We need to connect the behavior of type assignments with that of their corresponding contexts.

```
Lemma mupdate_lookup : (c : tass) (x:string),
lookup x c = (mupdate empty c) x.
```

```
Lemma mupdate_drop : (c: tass) Gamma x x',
mupdate Gamma (drop x c) x'
= if eqb_string x x' then Gamma x' else mupdate Gamma c x'.
```

# Properties of Instantiations

These are straightforward.

```
Lemma instantiation_domains_match: {c} {e},
instantiation c e ->
{x} {T},
lookup x c = Some T -> t, lookup x e = Some t.
```