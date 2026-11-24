In the actor model presented in chapter 4, we chose not to present support for composability of actor configurations. However, Agha, Mason, Smith, and Talcott present a model for open distributed systems (Agha et al., 1997), where actor configurations explicitly model the interface with their environment as a set of names for receptionists, \(\rho\), and a set of names for external actors, \(\chi\), as follows:

```
\((\alpha \mid \mu)_\chi^\rho,\)
```

with the following syntactic restrictions:

+   1. \(\rho \subseteq dom(\alpha), dom(\alpha) \cap \chi = \emptyset\).
+   2. If \(a \in dom(\alpha)\), then \(frv(\alpha(a)) \subseteq dom(\alpha) \cup \chi\).
+   3. If \((a \Leftarrow v) \in \mu\), then \(frv(a) \cup frv(v) \subseteq dom(\alpha) \cup \chi\).

The actor operational semantics (in figure 4.6) is extended with two rules for interaction with the environment:

```
\(\frac{a \in \chi}{(\alpha \mid \{(a \Leftarrow v)\} \uplus \mu)_\chi^\rho \xrightarrow{\text{out}_a[v]} (\alpha \mid \mu)_\chi^{\rho \cup (frv(v) \cap dom(\alpha))}}\)

\(\frac{a \in \rho \quad frv(v) \cap dom(\alpha) \subseteq \rho}{(\alpha \mid \mu)_\chi^\rho \xrightarrow{\text{in}_a[v]} (\alpha \mid \{(a \Leftarrow v)\} \uplus \mu)_\chi^{\rho \cup (frv(v) - dom(\alpha))}}\)
```

Two actor configurations

```
\(\kappa = (\alpha \mid \mu)_\chi^\rho\)
```

and

```
\(\kappa' = (\alpha' \mid \mu')_{\chi'}^{\rho'}\)
```

are composable only if:

+   1. \(dom(\alpha) \cap dom(\alpha') = \emptyset\),
+   2. \(\chi \cap dom(\alpha') \subseteq \rho'\), and
+   3. \(\chi' \cap dom(\alpha) \subseteq \rho\).

The actor configuration composition \(\kappa \mid \kappa'\) is defined as

```
\((\alpha \cup \alpha' \mid \mu \uplus \mu')_{(\chi \cup \chi') - (\rho \cup \rho')}^{\rho \cup \rho'}\)
```

Agha, Mason, Smith, and Talcott show that actor configuration composition is associative and commutative with \(\kappa_\emptyset = (\emptyset \mid \emptyset)_\emptyset^\emptyset\) as the identity configuration: