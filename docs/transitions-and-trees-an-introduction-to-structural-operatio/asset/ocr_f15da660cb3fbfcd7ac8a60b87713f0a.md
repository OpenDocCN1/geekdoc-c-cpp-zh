[VAR-DECLBSS]
(Dv, envv", sto[l |-> v]) ->_DV (envv', sto')
(var x := a; Dv, envv, sto) ->_DV (envv', sto')
where envv, sto |- a ->_a v
and l = envv next
and envv" = envv[x |-> l][next |-> new l]
[EMPTY-VARBSS]
(e, envv, sto) ->_DV (envv, sto)

Table A.3 Big-step semantics of variable declarations

# Terminal configurations

T_DecP = EnvP.

# The transition relation Transitions are of the form

env |- <Dp, envp> ->_Dp env'p

and the transition relation ->_Dp is defined as the least relation satisfying the transition rules in Table A.4.

[PROC-BIPBSS]
env |- (Dp, envp[p |-> (S, envv, envp)]) ->_Dp env'p
env |- (proc p is S ; Dp, envp) ->_Dp env'p
[PROC-EMPTY-BIPBSS]
env |- (e, envp) ->_Dp envp

Table A.4 Transition rules for procedure declarations assuming fully static scope rules

# A.3.5 Transition system for Stm

We here have the transition system (Gamma_Stm, ->_T, T_Stm).

# Configurations

Gamma_Stm = Stm x Sto U Sto.