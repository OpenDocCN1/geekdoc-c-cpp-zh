```
\lambda x.v(e) \rightarrow_\lambda e[v/x]
f(v_1, \dots, v_n) \rightarrow_\lambda v \quad f \in \mathcal{F}, v = [[f]](v_1, \dots, v_n)\nbr(true, e, \_) \rightarrow_\lambda e\nbr(false, \_, e) \rightarrow_\lambda e\n1^{st}(pr(\_, \_)) \rightarrow_\lambda v\n2^{nd}(pr(\_, v)) \rightarrow_\lambda v\nletrec x = v in e \rightarrow_\lambda e[v[(letrec x = v in v)/x]/x]
```

# Figure 4.5 Extended \lambda calculus reduction rules.

```
\frac{e \rightarrow_\lambda e'}{\alpha, [\mathbf{R}] \triangleright e \Downarrow_a \mu \quad \mu \xrightarrow{\text{fun}[a]} \alpha, [\mathbf{R}] \triangleright e' \Downarrow_a \mu \parallel \mu}\\ \alpha, [\mathbf{R}] \triangleright \text{new}(b) \Downarrow_a \mu \quad \mu \xrightarrow{\text{new}[a, d']} \alpha, [\mathbf{R}] \triangleright a' \Downarrow_a [\text{ready}(b)]_{d'} \parallel \mu \quad a' \text{ fresh}\\ \alpha, [\mathbf{R}] \triangleright \text{send}(a', v) \Downarrow_a \mu \quad \mu \xrightarrow{\text{snd}[a]} \alpha, [\mathbf{R}] \triangleright \text{nil} \Downarrow_a \mu \parallel \mu \cup \{ \langle a' \Leftarrow v \rangle \}\\ \alpha, [\mathbf{R}] \triangleright \text{ready}(b) \Downarrow_a \mu \parallel \{ \langle a \Leftarrow v \rangle \} \uplus \mu \quad \mu \xrightarrow{\text{rcv}[a, v]} \alpha, [b(v)]_a \Downarrow_a \mu
```

# Figure 4.6 Actor language operational semantics.

There are four rules, all of which apply to an actor \(a\), which we call *in focus*: the first one, labeled **fun**, specifies sequential progress within the actor. The other three rules specify creation of and communication with other actors, and apply respectively to actor redexes: \(\text{new}(b)\), \(\text{send}(a', v)\), and \(\text{ready}(b)\).

The **fun** rule subsumes functional computation using the extended \(\lambda\) calculus reduction rules presented in section 4.2.2.

The rule labeled **new** specifies actor creation, which applies when the focus actor \(a\)’s redex is \(\text{new}(b)\): actor \(a\) creates a new actor \(a'\). The behavior of \(a'\) is set to the value \(\text{ready}(b)\), the actor \(a\)’s redex is replaced by the new actor’s name \(a'\). \(a'\) must be fresh, that is, \(a' \notin \text{dom}(\mu) \cup \{a\}\).

The rule labeled **snd** specifies asynchronous message sending, which applies when the focus actor \(a\)’s redex is \(\text{send}(a', v)\): actor \(a\) sends a message containing value \(v\) to its acquaintaince \(a'\). Actor \(a\) continues execution, and the network \(\mu\) is extended with a new message \(\langle a' \Leftarrow v \rangle\).

The rule labeled **rcv** specifies message reception, which applies when the focus actor \(a\)’s redex is \(\text{ready}(b)\), and there is a message in \(\mu\) directed to \(a\), e.g., \(\langle a \Leftarrow v \rangle\).