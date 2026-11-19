![](bbox=[0.26, 0.1, 0.74, 0.4])

FIGURE 14.5: Graphical representation of MOD D

Due to this fact, the most obvious but incorrect way of defining k-anonymity is that an anonymous version D* of a MOD D satisfies k-anonymity provided that forall O in D and forall t in QID(O), there are at least k-1 other distinct MOBs in D* indistinguishable from O at time t. Under such definition, an adversary is able to conduct a privacy attack based on an attack graph formalized below.

**DEFINITION 14.12 Attack graph** [263] An attack graph associated with a MOD D and its anonymous version D* is a bipartite graph that consists of nodes for every individual I in D, called I-nodes, and nodes for every MOB id O in D*, called O-nodes. If and only if vt in QID(I)|D(O,t) sqsubseteq D*(O,t)], there is an edge (I, O) in G, where sqsubseteq denotes spatial containment.

**Example 14.7** Table 14.8 provides an incorrect 2-anonymity release of the MOD D (Table 14.7) based on space generalization. For example, all objects in AS(O1) = {O1, O4} are generalized to the smallest common region ([2, 1], [2, 2]) at time t1. Figure 14.6 presents the corresponding attack graph. An adversary can re-identify both I1 and I4 because there exist perfect matchings in the attack graph, that is, there are some O-nodes with degree 1. As a result, the adversary knows that O1 must map to I1 and O4 must map to I4.

In some subtler cases, the adversary can iteratively identify and prune edges that can not be part of any perfect matching to discover perfect matchings,