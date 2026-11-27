# Table 10.2 Define/Use Nodes for Variables in the Commission Problem

| Variable | Defined at Node | Used at Node |
| :--- | :--- | :--- |
| lockPrice | 7 | 24 |
| stockPrice | 8 | 25 |
| barrelPrice | 9 | 26 |
| totalLocks | 10, 16 | 16, 21, 24 |
| totalStocks | 11, 17 | 17, 22, 25 |
| totalBarrels | 12, 18 | 18, 23, 26 |
| locks | 13, 19 | 14, 16 |
| stocks | 15 | 17 |
| barrels | 15 | 18 |
| lockSales | 24 | 27 |
| stockSales | 25 | 27 |
| barrelSales | 26 | 27 |
| sales | 27 | 28, 29, 33, 34, 37, 38 |
| commission | 31, 32, 33, 36, 37, 38 | 32, 33, 37, 41 |

is wrong, it can be helpful to include them. Take your pick. We will refer to the various paths as sequences of node numbers.

Table 10.3 presents some of the du-paths in the commission problem; they are named by their beginning and ending nodes (from Figure 10.1). The third column in Table 10.3 indicates whether the du-paths are definition clear. Some

# Table 10.3 Selected Define/Use Paths

| Variable | Path (beginning, end) Nodes | Definition Clear? |
| :--- | :--- | :--- |
| lockPrice | 7, 24 | yes |
| stockPrice | 8, 25 | yes |
| barrelPrice | 9, 26 | yes |
| totalStocks | 11, 17 | yes |
| totalStocks | 11, 22 | no |
| totalStocks | 17, 25 | no |
| totalStocks | 17, 17 | yes |
| totalStocks | 17, 22 | no |
| totalStocks | 17, 25 | no |
| locks | 13, 14 | yes |
| locks | 19, 14 | yes |
| locks | 13, 16 | yes |
| locks | 19, 16 | yes |
| sales | 27, 28 | yes |
| sales | . 27, 29 | yes |
| sales | 27, 33 | yes |
| sales | 27, 34 | yes |
| sales | 27, 37 | yes |
| sales | 27, 38 | yes |