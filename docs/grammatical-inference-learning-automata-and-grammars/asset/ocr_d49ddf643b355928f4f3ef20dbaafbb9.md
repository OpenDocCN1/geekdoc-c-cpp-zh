| | λ | a |
|---|---|---|
| λ | 0 | 1 |
| a | 1 | 0 |
| b | 1 | 0 |
| aa | 0 | 1 |
| ab | 1 | 0 |

![](bbox=[0.508, 0.086, 0.805, 0.196])

(a) An observation table. (b) The corresponding automaton.
Fig. 13.1. The observation table and the corresponding automaton.

The meaning of the table can be made reasonably clear. By concatenating the name of a row _r_ with the name of a column _c_ we get a string _rc_. The string is in the language if the corresponding cell OT[_r_][_c_] contains a 1, and is not if it is a 0. If the table complies with certain conditions of consistency, an automaton can easily be extracted from the table. The automaton corresponding to Table 13.1(a) is depicted in Figure 13.1(b). We formally describe a procedure allowing us to extract a DFA from a table (when possible) in Section 13.1.2.

An observation table is a triple (STA, EXP, OT), where:

+   - STA = RED ∪ BLUE is a set of strings, denoting labels of states,
+   - RED ⊂ Σ* is a finite set of states,
+   - EXP ⊂ Σ* is the experiment set,
+   - BLUE = RED - Σ is the set of states successors of RED that are not RED,
+   - OT : STA × EXP → {0, 1, *} is a function such that:
+     OT[u||e] = 
+     { 1 if ue ∈ L
+       0 if ue ∉ L
+       * otherwise (not known). }

Again, to simplify, RED and BLUE will be sets of strings also used to label the states. There are a number of key ideas one wants to understand in order to grasp this algorithm.

**Definition 13.1.1 (Holes)** A hole in a table (STA, EXP, OT) is a pair (_u_, _e_) such that OT[_u_||_e_] = *.
A table is **complete** _iff_ it has no holes.

The problem with incomplete tables is that we do not have all the information needed to extract a DFA from a table. In Section 12.3 (page 243) this was the key problem and no satisfactory solution was given. Consider for instance Table 13.2(a). There are several holes that could be filled in various manners. For example, the hole corresponding to OT[ab][b] indicates that there is no fixed or known value for δ(_q_ab, b). In order to build a DFA from this incomplete table, we notice that δ(_q_ab, b) could just as well as _q_b as _q_ab. The situation is represented Figure 13.2(b).