# 6.6.2 Mixed scope rules

One can of course imagine a mix of dynamic and static scope rules. In this section we consider the case where we have dynamic scope rules for variables and static scope rules for procedures. Here we must perform the call of a procedure p using the variable bindings known at call time and the procedure bindings known when p was declared.

```
EnvP = Pnames → Stm × EnvP (6.3)
```

The transition rules for →DP describe how procedure environments are created from procedure declarations and can be found in Table 6.6.

| Rule | Expression |
| :--- | :--- |
| [PROC-BIPBSS] | env_v ⊢ (D_P, env_P[p → (S, env_P)]) →DP env'_P <br> env_v ⊢ < proc p is S ; D_P, env_P > →DP env'_P |
| [PROC-EMPTY-BIPBSS] | env_v ⊢ (ε, env_P) →DP env_P |

# Table 6.6 Transition rules for procedure declarations assuming mixed scope rules (dynamic for variables, static for procedures)

We now describe the behaviour of a procedure call. Since we assume dynamic scope rules for variables, we must execute the body of a procedure named p using the variable bindings known at call time but with the procedure bindings that were in effect when p was declared. The body of p and the bindings that were in effect at the time of declaration can be found by a lookup in the procedure environment. The rule for call p is shown in Table 6.7.

Please notice that the body S of procedure p may contain occurrences of call p. However, during the execution of S we can make use only of the procedure bindings env'_P that were in effect immediately before p was declared. Consequently, procedure calls cannot be recursive.

In Section 7.3 we will consider recursive procedure calls and show how they can be expressed within our setting.

**Problem 6.14** Apply the big-step transition rules for statements to the statement of Figure 6.2 and thereby show that the rules of Table 6.6 and 6.7 yield the expected result.