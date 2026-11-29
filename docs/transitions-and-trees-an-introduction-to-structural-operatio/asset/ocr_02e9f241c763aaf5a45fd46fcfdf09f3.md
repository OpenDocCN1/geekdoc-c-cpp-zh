| Rule | Semantics |
| :--- | :--- |
| [PAIR1FUN-SSS] | e1 => e1' \n (e1, e2) => (e1', e2) |
| [PAIR2FUN-SSS] | e2 => e2' \n (e1, e2) => (e1, e2') |
| [LET1FUN-SSS] | e1 => e1' \n let x = e1 in e2 => let x = e1' in e2 |
| [LET2FUN-SSS] | let x = v in e2 => e2[x -> v] |
| [LETREC1FUN-SSS] | e1 => e1' \n letrec f = e1 in e => letrec f = e1' in e |
| [LETREC2FUN-SSS] | letrec f = v in e => e[f -> (letrec f = v in v)] |
| [IF1FUN-SSS] | e => e' \n if e then e1 else e2 => if e' then e1 else e2 |
| [IF2FUN-SSS] | if # then e1 else e2 => e1 |
| [IF3FUN-SSS] | if ff then e1 else e2 => e2 |
| [APP1FUN-SSS] | e2 => e2' \n e1 e2 => e1 e2' |
| [APP2FUN-SSS] | e1 => e1' \n e1 v => e1' v |
| [APP3FUN-SSS] | (fn x.e) v => e[x -> v] |
| [APP4FUN-SSS] | c(e) => apply(c, e) if apply(c, e) is defined |

# Table 13.9 The small-step semantics of Flan

is defined by

```
fv(x) = {x}
fv(c) = ∅
fv((e1, e2)) = fv(e1) ∪ fv(e2)
fv(if e0 then e1 else e2) = fv(e0) ∪ fv(e1) ∪ fv(e2)
fv(fn x.e) = fv(e) \\ {x}
fv(let y = e1 in e2) = fv(e1) ∪ fv(e2) \\ {y}
fv(letrec y = e1 in e2) = fv(e1) ∪ fv(e2) \\ {y}
```