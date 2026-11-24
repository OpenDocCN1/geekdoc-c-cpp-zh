OPEN
\(\frac{P \xrightarrow{\bar{a}x} P' \quad a \neq x}{(vx)P \xrightarrow{\bar{a}x} P'}\)

RCOM
\(\frac{P \xrightarrow{a(x)} P' \quad Q \xrightarrow{\bar{a}u} Q' \quad u \notin \text{fn}(P)}{P \mid Q \xrightarrow{\tau} (\nu u)(P'\{u/x\} \mid Q')}\)

Figure 3.7 \(\pi\) calculus operational semantics rules for explicit restricted channel communication.

(3.7)       (3.6)
---------------------------------
\((vx)(a(b).P \mid \bar{a}x.Q) \xrightarrow{\tau} (vx)(P\{x/b\} \mid Q)\)
---------------------------------
\(a(b).P \mid (vx)\bar{a}x.Q \xrightarrow{\tau} (vx)(P\{x/b\} \mid Q)\)   STRUCT. (3.8)

However, for completeness, we want to make it explicit that process \((vx)\bar{a}x.P\) can can progress by creating a new channel x and writing it over channel a to the environment. The optional additional rules in figure 3.7 make this restricted channel communication explicit.

In the OPEN rule, the new label \(\bar{a}vx\) denotes this operation, where \(\text{fn}(\bar{a}vx) = \{a\}\) and \(\text{bn}(\bar{a}vx) = \{x\}\).

In order to make the derivation 3.8 using OPEN, we need another operational semantics rule, similar to COM, except enabling communication of restricted channels. We call that rule RCOM and it assumes that the name of the restricted channel u does not appear free in P, otherwise these free occurrences of u would be erroneously captured in the final expression \((vu)(P'\{u/x\} \mid Q)\). With these new rules, the alternative derivation of 3.8 follows, assuming that \(x \notin \text{fn}(P)\):

PREFIX , \(a \neq x\)
\(\frac{\bar{a}x.Q \xrightarrow{\bar{a}x} Q}{(vx)\bar{a}x.Q \xrightarrow{\bar{a}x} Q}\)   OPEN
---------------------------------
\(a(b).P \xrightarrow{a(b)} P\)
---------------------------------
\(a(b).P \mid (vx)\bar{a}x.Q \xrightarrow{\tau} (vx)(P\{x/b\} \mid Q)\)   RCOM.

Notice that the additional rules OPEN and RCOM are optional, since we could make the same derivation 3.8 for communicating restricted channels only with the rules in figure 3.6. The only difference if not using the additional optional rules is that process \((vx)\bar{a}x.P\) could make no progress in isolation, but this is also a reasonable semantics, since it can really make progress only when combined with another process \(a(b).Q\).