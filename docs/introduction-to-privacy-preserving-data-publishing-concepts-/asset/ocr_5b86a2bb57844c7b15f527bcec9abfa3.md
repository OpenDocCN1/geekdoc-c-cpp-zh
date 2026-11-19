| MOB | t1 | t2 |
|---|---|---|
| O1 | (2, 1) | (6, 2) |
| O2 | (3, 6) | (6, 6) |
| O3 | (2, 2) | (7, 7) |
| O4 | (4, 5) | (8, 4) |

| MOB | t1 | t2 |
|---|---|---|
| O1 | [(2, 1), (2, 2)] | (6, 2) |
| O2 | [(3, 5), (4, 6)] | [(6, 6), (7, 7)] |
| O3 | [(2, 1), (2, 2)] | [(6, 6), (7, 7)] |
| O4 | [(3, 5), (4, 6)] | [(8, 4)] |

and finally intrude a record owner's privacy. To avoid privacy attacks based on the notion of attack graph, MOB k-anonymity is to formally defined as follows.

# DEFINITION 14.13 MOB k-anonymity

[263] Let D be a MOD and D* its anonymized version. Given a set of QIDs for the MOBs in D, let G be the attack graph with respect to D and D*. D* satisfies the MOB k-anonymity provided that: (i) every I-node in G has at least degree k; and (ii) G is symmetric, i.e. whenever G contains an edge (Ii, Oj), it also contains the edge (Ij, Oi).

For MOB k-anonymity, the information loss is measured as the reduction in the probability of accurately determining the position of an object over all timestamps between the raw MOD D and its anonymous version D*. It is formally defined as follows:

```
IL(D, D') = \sum_{i=1}^n \sum_{j=1}^m (1 - 1/area(D^*(O_i, t_j))),
```

where area(D*(Oi, ti)) denotes the area of the region D*(Oi, ti). For example, in Table 14.8, area(D*(O1, t1)) is 2 while area(D*(O2, t2)) is 4.

# 14.4.2 Anonymization Algorithm for MOB k-Anonymity

The MOB anonymization algorithm in [263] is composed of two steps: identifying anonymization groups and generalizing the groups to common regions according to the QIDs while achieving minimal information loss.