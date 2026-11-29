Finally, we look up the location $l$ of the object named $o$ and store the results of the declaration in this location.

Again, note that the store modification that may be the result of performing the declarations will not be discarded but carries over. This is the case, since a store modification will have to take place if a new object is generated and this new object contains local variables.

# **Problem 9.10** Find the remaining transition rules in the semantics of **Stm**.

Programs are easily described, given what we now have. Transitions are of the form

```
envvmo, lib |- (P, sto) -> sto'
```

and the transition system is

```
(Prog x Sto U Sto, ->, Sto).
```

The transition rule [PROGRAMBSS] defining the transition relation is given in Table 9.16.

[PROGRAMBSS]
env_O^0 |- <Dv, env_V^0, sto> -> (env_V, sto^(1))
env_V, env_M^0, env_O^0 |- <Dc, lib^0> -> lib
env_V, env_M^0, env_O^0, lib |- <D_O, sto^(1)> -> (env_O, sto^(2))
env_V, env_M^0, env_O |- <S, sto^(2)> -> sto'
---------------------------------------------
envvmo, lib |- <Dv Dc D_O S, sto> -> sto'

Table 9.16 Transition rule for programs

The rule has four premises that describe the following.

+   1. First, we declare the global variables found in $D_V$ using the empty variable environment as the initial environment.

+   2. Then, we declare the classes from the empty class library using the global variable bindings and empty method and object environments.

+   3. Then, we declare the global objects found in $D_O$ using the global variable bindings and newly found class library. The method environment must be empty, since there are no global methods.

+   4. Finally, we execute the statement $S$ with the bindings that we now have.