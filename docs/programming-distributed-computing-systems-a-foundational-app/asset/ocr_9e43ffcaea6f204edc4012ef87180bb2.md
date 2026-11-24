```
{v/p} defined
(x!v | x?p = e) -> e{v/p} (RED-COMM)
{v/p} defined (RED-DEF)
(def x1 p1 = e1 ... and Xn Pn = en (x!v | e)) ->
(def x1 p1 = e1 ... and Xn Pn = en (e{v/p1} | e))
if true then e1 else e2 -> e1 (RED-IF-T)
if false then e1 else e2 -> e2 (RED-IF-F)
e -> e' (RED-DEC)
(d e) -> (d' e)
e1 -> e1' (RED-PRL)
(e1 | e2) -> (e1' | e2)
e1 == e1' (RED-STR)
e1 -> e2 e2 == e2'
e1' -> e2
```

Figure 8.6 Pict operational semantics.

compositions. Finally, the rule (RED-STR) formalizes the intuition that structurally congruent processes are equivalent from an operational semantics perspective.

# 8.2.3 Operational Semantics of Distribution and Mobility

The operational semantics for Nomadic Pict extends the reduction relation of the Pict operational semantics by considering configurations of the form \(\Gamma \vdash \text{\textit{lp}}\), where \(\Gamma\) represents a typing context, and \(\text{\textit{lp}}\) represents a located process. A located process \(\text{\textit{e}}@\text{\textit{s}}\) denotes that process \(\text{\textit{e}}\) is executing at agent \(\text{\textit{a}}\). The judgment \(\Gamma \vdash \text{\textit{a}}@\text{\textit{s}}\) means that agent \(\text{\textit{a}}\) is located at site \(\text{\textit{s}}\) according to the type context \(\Gamma\).

The agent expressions are given a reduction semantics as illustrated in figure 8.7. The (RED-AGNT) rule specifies the creation of a new agent named \(\text{\textit{b}}\) at the same site \(\text{\textit{s}}\) as the creating agent \(\text{\textit{a}}\). Agent \(\text{\textit{a}}\) executes \(\text{\textit{e}}_2\) while agent \(\text{\textit{b}}\) executes \(\text{\textit{e}}_1\). The name \(\text{\textit{b}}\) is bound both in \(\text{\textit{e}}_1\) and \(\text{\textit{e}}_2\). The (RED-MIGR) rule specifies the migration of agent \(\text{\textit{a}}\) to site \(\text{\textit{s}}\) and its subsequent execution of expression \(\text{\textit{e}}\). The (RED-PICT) rule specifies internal computation within an agent \(\text{\textit{a}}\). It subsumes the concurrent execution of processes for Pict specified in figure 8.6. In particular, interprocess communication via a channel ((RED-COMM) rule) can only occur if the writing and reading processes are located at the same agent \(\text{\textit{a}}\). The last two rules, (RED-SNDF) and (RED-SNDF), respectively specify local communication when both agents \(\text{\textit{a}}\) and \(\text{\textit{b}}\) are co-located, case in which it is successful, and when they are not, case in which it fails. Sewell et al. (2010) does not specify formally a semantics for the wait and terminate primitives.