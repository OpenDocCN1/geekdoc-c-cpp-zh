| [NONE-SEQBSS] | envvMO, sto |- e -> envvMO |
| [SOME-SEQBSS] | envvMO, sto |- O -> envvMO" |
| | envvMO, sto |- O.o -> envvMO' |
| | where envvMO''o = l |
| | and sto l == envvMO' |

# Table 9.12 The semantics of object sequences

The semantics of object expressions is given in Table 9.13.

The evaluation of an object expression can modify the store, since the object expression can start with a dynamically created object that will typically need to use new locations. To see this, consider the rule [NEWBss]. Here, the first premise envvO |- (Dv, envvMO', sto) -> (envv'', sto') describes that the local declarations of the class are performed. The local variables will need to be bound to fresh locations.

Note that, for an object expression new c.O, the rule [SEQ-EXPBss] and then the rule [NONE-SEQBss] from Table 9.12 will eventually be invoked to return an environment triple. Since we want to return all three components in our evaluation of an object expression, the envM component will have to be present as an assumption in the semantics of object sequences, even though a method environment does not appear to be necessary when the rules for sequences are seen in isolation.

Arithmetic expressions have a big-step semantics which is almost as before. Transitions are of the form

```
envvMO, lib, sto |- a -> v,
```

so the transition system is

```
(Aexp, ->, Z),
```

The notable modification is the rule for extended variables; here we may dynamically create an object and return the value of one of its instance variables. Therefore the evaluation must be relative to the class library lib. Note that any store modifications that may result from evaluating an extended variable of this kind are discarded in the conclusion of [EVARBss]. This rule can be seen in Table 9.14.

# A moment's thought 9.6 Why are the store modifications discarded?