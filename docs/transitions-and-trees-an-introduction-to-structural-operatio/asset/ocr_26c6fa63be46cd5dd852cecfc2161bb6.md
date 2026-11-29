[plus-bump_bs]
env v, sto |- e1 ->_t v1   env v, sto |- e2 ->_t v2
-----------------------------------------------
env v, sto |- e1+e2 ->_t v
where v = v1 + v2

[minus-bump_bs]
env v, sto |- e1 ->_t v1   env v, sto |- e2 ->_t v2
-----------------------------------------------
env v, sto |- e1-e2 ->_t v
where v = v1 - v2

[mult-bump_bs]
env v, sto |- e1 ->_t v1   env v, sto |- e2 ->_t v2
-----------------------------------------------
env v, sto |- e1*e2 ->_t v
where v = v1 . v2

[parent-bump_bs]
env v, sto |- e1 ->_t v1
-----------------------
env v, sto |- (e1) ->_t v1

[num-bump_bs]
env v, sto |- n ->_t v if N[[n]] = v

[var-bump_bs]
env v, sto |- x ->_t v if env v x = l and sto l = v

Table 13.1 Big-step operational semantics of Expr (arithmetic part)

# 13.2.2 Semantics

The semantics of Bump is revised slightly, since we now have a single syntactic category of expressions and since we can now have Boolean-valued variables.

For expressions, we define the transition system

```
(Exp U Z U {tt, ff}, ->, Z U {tt, ff}),
```

where the transition relation is defined by the rules in Table 13.1 and additional rules for the Boolean operations. The latter rules are not presented here but are straightforward.

# 13.2.3 Types in Bump

The syntactic category of types is called Types and is ranged over by T. A subset of this category is the set of base types, ranged over by the metavariable B. The type rules that we present in the following will guarantee that the type of an expression will always be a base type.

The type of a declaration or a statement will simply be ok; we say that the declaration or statement is well-typed.