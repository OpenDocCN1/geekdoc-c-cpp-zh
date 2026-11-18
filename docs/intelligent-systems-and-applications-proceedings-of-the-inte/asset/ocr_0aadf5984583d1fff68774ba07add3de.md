# Table 1. Energy distribution result in total power supply ≥ total power demand

| MIA ID | Power demand | Priority-based | RR-based | Proposed |
|---|---|---|---|---|
| MIA1 | 3 | 0 | 1 | 1.2 |
| MIA2 | 2 | 0 | 0 | 0.8 |
| MIA3 | 1 | 0 | 0 | 0.4 |
| MIA4 | 4 | 4 | 3 | 1.6 |
| MIA5 | -1 | 0 | 0 | 0 |
| MIA6 | -3 | 0 | 0 | 0 |
| MIA7 | -2 | 0 | 0 | 0 |
| Average | 0.57 | 0.57 | 0.57 | 0.57 |
| SD | | 1.51 | 1.13 | 0.65 |
| Var | | 1.96 | 1.1 | 0.36 |

# Table 2. Energy distribution result in total power supply < total power demand

| MIA ID | Power demand | Priority-based | RR-based | Proposed |
|---|---|---|---|---|
| MIA1 | -3 | -1 | 0 | -1.2 |
| MIA2 | -2 | -2 | 0 | -0.8 |
| MIA3 | -1 | -1 | 0 | -0.4 |
| MIA4 | -4 | 0 | -4 | -1.6 |
| MIA5 | 1 | 0 | 0 | 0 |
| MIA6 | 3 | 0 | 0 | 0 |
| MIA7 | 2 | 0 | 0 | 0 |
| Average | -0.57 | -0.57 | -0.57 | -0.57 |
| SD | | 0.79 | 1.51 | 0.65 |
| Var | | 0.53 | 1.96 | 0.36 |

Therefore, the \(SUG_{SUM} = 6\), \(DEG_{SUM} = -10\) and \(Diff = -4\). We can find out that the power supply has 4 units less than demand by \(Diff\). In the Table 2, since the total power supply is less than demand. Our method will allocate the power by proportional manner to every demanders. The advantage is that every demanders can get power from supplier in the grid and reduce the cost for buying power from utility.

In Priority-based method, the MIA4 does not have to buy any power from utility, this case cause the unfair situation. Because the demand power unit of MIA4 is the most. But it does not need to pay extra cost to buy power from utility. It is unfair to MIA1, MIA2 and MIA3. Besides, in the part of RR-based. Although MIA4 has the most power demand, but it should not have to pay all the extra cost to buy power from utility. This let MIA1, MIA2 and MIA3 do not need to pay anymore cost to satisfy their demand. In our method, we use the user charge strategy, the more demand they need, and the more cost they should pay. In this case, the \(Var\) and \(SD\) in our method is also smaller than