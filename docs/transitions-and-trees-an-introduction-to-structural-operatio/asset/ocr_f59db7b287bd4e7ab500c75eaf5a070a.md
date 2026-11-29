[CALL-VBSS]
\(\frac{envv'_v [x \mapsto l][next \mapsto new l], env'_p \vdash \langle S, sto[l \mapsto v] \rangle \to sto'}{envv, envp \vdash \langle call\ p(a), sto \rangle \to sto'}\)
where \(envp\ p = (S, x, envv', envp'), envv, sto \vdash a \to_a v\) and \(l = envv\ next\)

[CALL-V-RECBSS]
\(\frac{envv'_v [x \mapsto l][next \mapsto new l], env'_p[p \mapsto (S, x, envv', envp')] \vdash \langle S, sto[l \mapsto v] \rangle \to sto'}{envv, envp \vdash \langle call\ p(a), sto \rangle \to sto'}\)
where \(envp\ p = (S, x, envv', envp'), envv, sto \vdash a \to_a v\) and \(l = envv\ next\)

# Table 7.4 Transition rules for procedure calls using call-by-value