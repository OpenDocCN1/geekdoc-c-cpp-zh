| Rule | Semantics |
| :--- | :--- |
| [PAIR-1-FUN-SSS] | e1 => e1' \n (e1, e2) => (e1', e2) |
| [PAIR-2-FUN-SSS] | e2 => e2' \n (e1, e2) => (e1, e2') |
| [LET-1-FUN-SSS] | e1 => e1' \n let x = e1 in e2 => let x = e1' in e2 |
| [LET-2-FUN-SSS] | let x = v in e2 => e2[x -> v] |
| [APP-1-FUN-SSS] | e2 => e2' \n e1 e2 => e1 e2' |
| [APP-2-FUN-SSS] | e1 => e1' \n v e1 => v e1' |
| [APP-3-FUN-SSS] | (fn x.e) v => e[x -> v] |
| [APP-4-FUN-SSS] | c v => apply(c, v) |

Table 12.2 Some of the small-step semantics of Flan

show by an appropriate program example that the two semantics are not equivalent.

**Problem 12.13** Implement the big-step semantics of Flan in SML.

# 12.4.3 A small-step semantics of Flan

It is of course also possible to give a small-step semantics of Flan. Here the transition system is (Fexp U Values, =>, Values), where => is defined by the rules in Table 12.2 - and rules for conditionals and recursive local declarations, not presented here. In the semantics we use substitutions instead of environments; we leave the definition of substitution as an exercise for the reader.

Note how the small-step semantics is reminiscent of the reduction rules of the applied λ-calculus. Also note that our semantics is a call-by-value semantics, since the argument of an application must be a value (and applied to an abstraction) for the application itself to reduce.

**Problem 12.14** Give an inductive definition of substitution in Flan. Hint: The definition is similar in spirit to that of substitution in the λ-calculus.