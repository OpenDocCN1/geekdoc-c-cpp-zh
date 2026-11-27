# Table 10.4 Define/Use Paths for Commission

| Variable | Path (beginning, end) Nodes | Feasible? | Definition Clear? |
|---|---|---|---|
| commission | 31, 32 | yes | yes |
| commission | 31, 33 | yes | no |
| commission | 31, 37 | no | n/a |
| commission | 31, 41 | yes | no |
| commission | 32, 32 | yes | yes |
| commission | 32, 33 | yes | yes |
| commission | 32, 37 | no | n/a |
| commission | 32, 41 | yes | no |
| commission | 33, 32 | no | n/a |
| commission | 33, 33 | yes | yes |
| commission | 33, 37 | no | n/a |
| commission | 33, 41 | yes | yes |
| commission | 36, 32 | no | n/a |
| commission | 36, 33 | no | n/a |
| commission | 36, 37 | yes | yes |
| commission | 36, 41 | yes | no |
| commission | 37, 32 | no | n/a |
| commission | 37, 33 | no | n/a |
| commission | 37, 37 | yes | yes |
| commission | 37, 41 | yes | yes |
| commission | 38, 32 | no | n/a |
| commission | 38, 33 | no | n/a |
| commission | 38, 37 | no | n/a |
| commission | 38, 41 | yes | yes |

of the du-paths are trivial — for example, those for lockPrice, stockPrice, and barrelPrice. Others are more complex: the while-loop (node sequence <14, 15, 16, 17, 18, 19, 20>) inputs and accumulates values for totalLocks, totalStocks, and totalBarrels. Table 10.3 only shows the details for the totalStocks variable. The initial value definition for totalStocks occurs at node 11, and it is first used at node 17. Thus, the path (11, 17), which consists of the node sequence <11, 12, 13, 14, 15, 16, 17>, is definition clear. The path (11, 22), which consists of the node sequence <11, 12, 13, 14, 15, 16, 17, 18, 19, 20>*, 21, 22>, is not definition clear because values of totalStocks are defined at node 11 and (possibly several times at) node 17. (The asterisk after the while-loop is the Kleene Star notation used both in formal logic and regular expressions to denote zero or more repetitions.)

# 10.1.2 du-Paths for Stocks

First, let us look at a simple path: the du-path for the variable stocks. We have DEF(stocks, 15) and USE(stocks, 17), so the path <15, 17> is a du-path with respect to stocks. No other defining nodes are used for stocks, therefore, this path is also definition-clear.