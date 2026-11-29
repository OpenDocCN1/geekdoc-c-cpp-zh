| Rule | Inference Rule |
|---|---|
| [EQUALS-1-BSS] | \(\frac{env_V, sto \vdash a_1 \rightarrow_a v_1 \quad env_V, sto \vdash a_2 \rightarrow_a v_2}{env_V, sto \vdash a_1 = a_2 \rightarrow_b \text{tt}}\) if \(v_1 = v_2\) |
| [EQUALS-2-BSS] | \(\frac{env_V, sto \vdash a_1 \rightarrow_a v_1 \quad env_V, sto \vdash a_2 \rightarrow_a v_2}{env_V, sto \vdash a_1 = a_2 \rightarrow_b \text{ff}}\) if \(v_1 \neq v_2\) |
| [GREATERTHAN-1-BSS] | \(\frac{env_V, sto \vdash a_1 \rightarrow_a v_1 \quad env_V, sto \vdash a_2 \rightarrow_a v_2}{env_V, sto \vdash a_1 < a_2 \rightarrow_b \text{tt}}\) if \(v_1 < v_2\) |
| [GREATERTHAN-2-BSS] | \(\frac{env_V, sto \vdash a_1 \rightarrow_a v_1 \quad env_V, sto \vdash a_2 \rightarrow_a v_2}{env_V, sto \vdash a_1 < a_2 \rightarrow_b \text{ff}}\) if \(v_1 \nless v_2\) |
| [NOT-1-BSS] | \(\frac{env_V, sto \vdash b \rightarrow_b \text{tt}}{env_V, sto \vdash \neg b \rightarrow_b \text{ff}}\) |
| [NOT-2-BSS] | \(\frac{env_V, sto \vdash b \rightarrow_b \text{ff}}{env_V, sto \vdash \neg b \rightarrow_b \text{tt}}\) |
| [PARENT-BSS] | \(\frac{env_V, sto \vdash b_1 \rightarrow_b v}{env_V, sto \vdash (b_1) \rightarrow_b v}\) |
| [AND-1-BSS] | \(\frac{env_V, sto \vdash b_1 \rightarrow_b \text{tt} \quad env_V, sto \vdash b_2 \rightarrow_b \text{tt}}{env_V, sto \vdash b_1 \wedge b_2 \rightarrow_b \text{tt}}\) |
| [AND-2-BSS] | \(\frac{env_V, sto \vdash b_1 \rightarrow_b \text{ff}}{env_V, sto \vdash b_1 \wedge b_2 \rightarrow_b \text{ff}}\) (\(i \in \{1, 2\}\)) |

Table A.2 Big-step transition rules for \(\rightarrow_b\)

# A.3.4 Transition system for DecP

Our semantics is given by the transition system \((\Gamma_{\mathbf{DecP}}, \rightarrow_{DP}, T_{\mathbf{DecP}})\).

# Configurations

\(\Gamma_{DP} = (\mathbf{DecP} \times \mathbf{EnvP}) \cup \mathbf{EnvP},\)
\(T_{DP} = \mathbf{EnvP}.\)