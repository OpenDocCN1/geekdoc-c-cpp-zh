
is denoted BV. Note that every valuation can easily be extended to a function from propositional formulas in FB to B. Upon executing an action a in a state with valuation v, a state with a possibly different valuation v' results. The resulting valuation v' is called the effect of the execution of action a in a state with valuation v. The effect of action execution can be captured by the following function:

```
effect : A x BV -> BV.
```

The effect function is a parameter of the operational semantics of a process theory with guarded commands. As in the previous chapter, the notion of a transition-system space needs to be redefined. In the current context, it is needed to integrate valuations of propositional variables as explained above. A transition-system space over a set of states is equipped with the following predicates and relations:

- Predicates $\langle -, v \rangle \downarrow$ for each $v \in BV$;
- Relations $\langle -, v \rangle \xrightarrow{a} \langle effect(a, v) \rangle$ for each $v \in BV, a \in A$.

The above notation emphasizes that termination predicates and action relations are defined for the combinations of states and valuations. An alternative notation that is in use attaches valuations to the predicate and transition arrows, leading for example to $s \xrightarrow{a,v,v'} s'$ instead of $\langle s, v \rangle \xrightarrow{a} \langle s', v' \rangle$ (with s and s' states and v' = effect(a, v)). This last notation suggests that any valuation-action-effect triple can be seen as a (structured) action itself.

Table 10.2 gives the term deduction system underlying the standard term model for theory (BSP + GC)(A). Several interesting observations can be made with respect to this term deduction system. First, as already mentioned, the effect function effect is a parameter of the term deduction system, which means that the transition systems associated to terms depend on this function. Second, as usual, only (BSP + GC)(A)-terms are considered that do not contain process variables. However, process terms may have propositional variables in guards, because the deduction rules for the guarded-command operators evaluate the guards. (BSP + GC)(A)-terms thus do not need to be closed with respect to propositional variables, but only with respect to process variables. This implies that, for a given effect function, the transition system associated to a (BSP + GC)(A)-term that is closed with respect to process variables captures the behavior for all possible valuations of the propositional variables at any point during the execution of the process.

**Example 10.2.1** (Transition systems of (BSP + GC)(A)-terms) Let P be a propositional variable, and assume for simplicity that it is the only propositional variable. This means that there are two valuations, $v_t$ with $v_t(P) = true$

## 10.2. Guarded commands

**TDS(BSP + GC(A), effect)**

Signature: constant 0, 1; unary: $(a.\_) a \in A$. $(\phi : - \rightarrow) \phi \in \text{FB}$; binary: $- + -$.

Variables: $x, x', y, y'$.

| Rule | Rule |
|------|------|
| $(x, v) \xrightarrow{a}_v (x, \text{effect}(a, v))$ | $(1, v) \downarrow$ |
| $(x, v) \xrightarrow{a}_v (x', v')$ | $(y, v) \xrightarrow{a}_v (y', v')$ |
| $(x + y, v) \xrightarrow{a}_v (x', v')$ | $(x + y, v) \xrightarrow{a}_v (y', v')$ |
| $(x, v) \downarrow$ | $(y, v) \downarrow$ |
| $(x + y, v) \downarrow$ | $(x + y, v) \downarrow$ |
| $(x, v) \xrightarrow{a}_v (x', v')$, $v(\phi) = \text{true}$ | |
| $(x, v) \downarrow$, $v(\phi) = \text{true}$ | |
| $(\phi : - \rightarrow x, v) \xrightarrow{a}_v (x', v')$ | $(\phi : - \rightarrow x, v) \downarrow$ |

Table 10.2. Term deduction system for (BSP + GC)(A) (with \(\phi \in \mathbf{FB}, a \in A, v, v' \in BV\)).

![](img/619ff34883e27f18a1edbc94b2635249_356_0.png)

Fig. 10.1. The transition system corresponding to \(t.a.1\).

and $v_f$ with $v_f(P) = false$. Thus, $BV = \{v_t, v_f\}$. Let $t$ be an action in $A$ such that for both valuations $v \in BV$, $effect(t, v) = v_t$. Assume that action $a$ does not change a valuation, i.e., $effect(a, v) = v$ for both $v \in BV$.

Consider term $t.a.1$. Figure 10.1 shows the transition system corresponding to this term. The figure visualizes that transitions and termination depend on the valuation of propositional variables.

Figure 10.1 shows that the transition system of a term captures the behavior for all possible valuations for the propositional variables. By assuming an initial valuation, a concrete transition system for that situation can be obtained. For example, when assuming $v_t$ as the initial valuation, term $t.a.1$ results in a transition system of three states with only two transitions. When $v_f$ is the initial valuation, the transition system also has three states and two transitions. The first transition of this transition system changes the valuation from $v_f$ to $v_t$.

One could wonder whether it is relevant to capture transition $(a.1, v_f) \xrightarrow{a} (1, v_f)$ in the transition system. It is clear that this transition can never occur, irrespective of the valuation of the propositional variable $P$ in the initial state. Nevertheless, it is important to capture also this behavior, as becomes clear later on when considering equivalence of processes. As already mentioned, a transition system in the current framework captures the behavior for *all possible* valuations of the propositional variables *in all states* that may occur during the execution of the process.

Another aspect is worth illustrating is the impact of *the effect function* on state transitions. Assume for example, that also action $t$ has no effect on the valuation of propositional variable $P$. This would result in a change of transition $(t.a.1, v_f) \xrightarrow{a} (a.1, v_t)$ into $(t.a.1, v_f) \xrightarrow{a} (a.1, v_f)$.

Finally, consider the term $t.(P \rightarrow a.1)$, assuming the original definition for the effect function. Despite the fact that this term has a propositional variable, the term deduction system of Table 10.2 associates a transition system with it. The transition system, shown in Figure 10.2, is very similar to the transition system of Figure 10.1. It has different terms associated with the top two states, and the rightmost transition between the bottom two states does not exist, i.e., $(P \rightarrow a.1, v_f) \xrightarrow{a}$. It is interesting to observe that, irrespective of the initial valuation of the propositional variable, the observable transitions of the two transition systems in Figures 10.1 and 10.2 are identical.

The introduction of propositional variables and valuations of those variables has led to an adapted notion of transition-system spaces. It is also necessary to reconsider the notion of bisimilarity. The following example illustrates that it is important to require that two processes can only be bisimilar if they behave the same in all states for all possible valuations of the propositional variables in those states.

### Example 10.2.2. (Guarded commands and equivalence of processes)

Consider again terms $t.a.1$ and $t.(P \rightarrow a.1)$ of Example 10.2.1, and their transition systems given in Figures 10.1 and 10.2. As already explained, when considering any given specific initial valuation of the propositional variable $P$, these transition systems behave the same. Nevertheless, $t.a.1 = t.(P \rightarrow a.1)$

![](img/619ff34883e27f18a1edbc94b2635249_358_0.png)

Fig. 10.2. The transition system corresponding to $t.(P \rightarrow a.1)$.

cannot be derived from theory (BSP + GC)(A), for the simple reason that the theory does not have any axioms to reason in general about processes with propositional variables. As a consequence, the guarded command in the right-hand term cannot be resolved, and it cannot be eliminated.

This apparent mismatch is intentional. The mentioned pair of terms and the processes they define should not be identified. The reason for this becomes clear when considering the extension of parallel composition. Consider again term $t.(P \rightarrow a.1)$. After execution of t, propositional variable P is false, but by activity in a parallel component it might be that P has turned false again when action a is attempted, effectively blocking the execution of a. The a action cannot be blocked in the process specified by term $t.a.1$. As an example, assume the mentioned processes are running in parallel with the process f.1, where f is an action in A such that for all valuations $v \in BV$, $effect(f, v) = v_f$ (with $v_f$ the valuation defined in Example 10.2.1 that sets P to false). The resulting processes $t.a.1 \parallel f.1$ and $t.(P \rightarrow a.1) \parallel f.1$ are not equivalent (see Exercise 10.2.3).

By defining an appropriate notion of bisimilarity on the transition systems generated by the operational semantics, it can be ensured that pairs of terms as the one discussed in this example are not bisimilar. The essential point is that all possible valuations of propositional variables should be considered in all states of a process.

### Definition 10.2.3 (Bisimilarity)

Assume a transition-system space with states S over the set of labels A. A binary relation R on the set of states S is a bisimulation relation if and only if the following transfer conditions hold:
