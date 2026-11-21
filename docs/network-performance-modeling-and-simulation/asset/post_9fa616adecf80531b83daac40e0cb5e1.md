
server). Since the set of enabled transitions is preserved by the rules defined in the work for the untimed case^7,10, it is only necessary to check:
- i) the rate of each decolored transition - there should be no dependency of the transition rates from a specific color;
- ii) the semantics of each decolored transition - there should be no semantics defined on the specific color.

For example, in the SWN of Fig. 3.14, if we want to decolor place P1 and transition T2, then the rate of T2 should be independent of the specific color instances for which T2 can fire. This means that a rate of T2 equal to μ when exactly one token is in place P1, and equal to ν when two or more tokens are in P1 is permissible, while a rate μ when T2 fires for color q1 and ν for all other colors is not allowed. Moreover, since we cannot allow any dependency of transition semantics from a specific color value, we can allow a general infinite-server policy, with a transition rate that depends on the total number of tokens in P1, while it is clearly not possible to allow an infinite-server semantics with respect to different colors, but single-server within another color (from a modelling point of view, this would mean that one server is dedicated to each color).

Two new rules can be defined, that allow the elimination of portions of a color component rather than the whole component.

## CRR2: Elimination of a color if not immediately used

Rule CRR2 applies when a new color is “created” by transition t but it is not immediately used in a synchronization. The creation of the new color can therefore be postponed.

This reduction is illustrated in Fig. 3.16: the color to be eliminated corresponds to variable x. This variable is “created” by t1, since it appears only once in the function associated with the arc from t1 to p, and it does not appear in the predicate of t1. We are assuming that x appears only once in the input and output functions of p, and that this color is not used by transition t2 in a synchronization: indeed t2 has only one input arc from p, with an associated function that is simple and contains only one occurrence of x. This same variable appears in at least one output arc function of t2. Moreover, the rate/weight of t1 does not depend on the specific value assigned to x. We further assume, without loss of generality, that x corresponds to the first component in

![](img/ee6f45e0bb55740277c3dd78c38f2d88_106_0.png)

![](img/ee6f45e0bb55740277c3dd78c38f2d88_106_1.png)

FIGURE 3.16. The effect of the color reduction rule $CRR_2$

the color domain of $p$.

The reduction removes the color from the color domain of $t_1$ and of $p$; as a consequence, variable $x$ disappears from the input and output arc functions of $p$. The effect of this reduction is to “merge” all the color instances of $t_1$ with the same value of the variable $x$, and “merge” all the color instances of $p$ with the same first component.

By observing the effect of the reduction on the unfolding, one can realize that the instances of $t_1$ that are merged were in free-choice conflict in the original net. If $C_1$ is the type of $x$, then the number of concurrently enabled instances of $t_1$ (in any marking) is reduced by a factor $|C_1|$ by the application of the rule. To compensate the loss of concurrency it is therefore necessary to multiply the weight/rate of (each instance of) $t_1$ by $|C_1|$.

On the contrary, by merging the instances of $p$, we may increase the number of (possibly) enabled instances of $t_2$ ($x$ is no longer constrained by the marking of $p$). This is a problem only if $t_2$ is timed. In this case we require an infinite-server semantics for $t_2$, and divide its rate by the cardinality of the color class $C_1$ of $x$. The reason for dividing the rate by $|C_1|$ is that, after the reduction, $t_2$ makes a (free) choice of a value for $x$ among the objects in $C_1$ and we assume a uniform probability distribution over C1.

## CRR3: Elimination of a color “swallowed” by a transition

Rule CRR3 applies when a color is “destroyed” (or swallowed) by a transition, but it could have been already eliminated before by the firing that put tokens into the input place of the transition. The reduction anticipates the color elimination of one step.

The reduction is illustrated in Fig. 3.17: the color to be eliminated corresponds to variable x. We are again assuming (without loss of generality) that x corresponds to the first component in the color domain of p (the input and output arc functions of p are simple functions, and x appears only once in all of them). The variable x is “swallowed” by t2 (it doesn’t appear in any output arc function), however, since it is not used by t2 (the only output transition of p) in a synchronization, and provided that the rate/weight function associated with t2 does not depend on the specific color assigned to variable x, it can be removed from the color domain of t2; as a consequence, the corresponding color component of p should be removed as well. After the reduction, x may be “swallowed” by some input transition of p (all those transitions that do not have variable x in any output arc function). In Fig. 3.17 we consider a case in which x does not disappear from the color domain of the input transitions (t11, ..., t1k) of p. Note that transitions t11, ..., t1k do not have necessarily the same number of input, output and inhibition places as the picture may suggest.

The effect of this reduction is to merge all the instances of p with equal first component, and all the instances of t2 with the same value of x. If t2 is timed with infinite-server semantics, then the timed behavior can be preserved by keeping the infinite-server semantics after the reduction. If t2 is timed with single-server semantics, then the reduction is possible only if it is color-safe for any color in its color domain (a place p is color safe for color q if there can be at most one token of color q in p, in any reachable state): in this case the semantics of t2 is changed to infinite-server in the reduced net. If t2 is immediate, no problem arises, because the merged instances of t2 are non-conflicting in the original net (conflicts exist neither among the different instances, nor with respect to other transitions). The transitions t11, ..., t1k are not affected by the reduction (their color domains and enabling conditions remain unchanged).

x appears either in f1, or in fxi or in f1

![](img/ee6f45e0bb55740277c3dd78c38f2d88_108_0.png)

x appears either in f1n, or in fxi or in f1n

![](img/ee6f45e0bb55740277c3dd78c38f2d88_108_1.png)

FIGURE 3.17. The effect of the color reduction rule CRR3

## CRR4: Manipulation of non free-choice conflicts of immediate transitions

This reduction rule is an extension of rule RR9 to the colored case. The rule can be applied when the structure of the subnet to be reduced is the same as that considered by rule RR9, while all places and transitions have the same color domain and all arc functions are identity functions. Indeed, in this case the colored subnet is just a superposition of several identical (not connected) uncolored nets, and the reduction rule works on all the copies at the same time. The color domain of the new set of timed transitions that replace the timed transition and the conflicting immediate transitions in the original net is equal to the color domain of the originating transitions, and all arc functions are still identities.

For example, let us consider a SWN model with the same net structure as the GSPN model in Fig. 3.4(a), with color domain C1 x C2 for all transitions and places, except for p8 and p9 that may have different color domains, and with function < x, y > associated with all arcs in the net except for the input arcs of T that may be associated with any type of function, possibly containing occurrences of variables x and y. This means that there are |C1| |C2| identical (and not connected) replicas of the net comprising T1, t1, t2, p1, p2, p3 and p4. The SWN model obtained after the reduction has the same net structure of the GSPN model in Fig. 3.4(b), color domain C1 x C2 for all places except p8 and p9 (that maintain their previous color domain) and for all transitions, and function < x, y > associated with all arcs in the net (except those associated with the arcs out of p8 and p9 that remain unchanged).

Concerning the specification of the timing aspects, the same considerations already made in the uncolored case apply.

Observe that in the example above the identity functions on the input and output arcs of place p are actually expressed using the same tuple of variables. When all the input/output arc functions of the place are identity functions, but use different variables (e.g., if all the input/output arc functions of T in the example were < a, b > instead of < x, y >), the reduction rule can still be applied after a renaming of the variables. Indeed, the behavior of an SWN model is not affected by a renaming of variables, provided that all occurrences of the same variable in the input, inhibition and output arc functions and in the predicate associated with the same transition are renamed consistently.
