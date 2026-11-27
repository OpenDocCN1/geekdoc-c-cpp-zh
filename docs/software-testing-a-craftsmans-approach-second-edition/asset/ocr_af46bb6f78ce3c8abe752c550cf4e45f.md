# Definition

A definition-clear path with respect to a variable v (denoted dc-path) is a definition-use path in PATHS(P) with initial and final nodes DEF (v, m) and USE (v, n) such that no other node in the path is a defining node of v.

Testers should notice how these definitions capture the essence of computing with stored data values. Du-paths and dc-paths describe the flow of data across source statements from points at which the values are defined to points at which the values are used. Du-paths that are not definition-clear are potential trouble spots.

# 10.1.1 Example

We will use the commission problem and its program graph to illustrate these definitions. The numbered pseudocode is given next, followed by a program graph constructed according to the procedures we discussed in Chapter 4. This program computes the commission on the sales of the total numbers of locks, stocks, and barrels sold. The while-loop is a classical sentinel controlled loop in which a value of –1 for locks signifies the end of the sales data. The totals are accumulated as the data values are read in the while-loop. After printing this preliminary information, the sales value is computed, using the constant item prices defined at the beginning of the program. The sales value is then used to compute the commission in the conditional portion of the program.

```
1 Program Commission (INPUT,OUTPUT)

2 Dim locks, stocks, barrels As Integer
3 Dim lockPrice, stockPrice, barrelPrice As Real
4 Dim totalLocks, totalStocks, totalBarrels As Integer
5 Dim lockSales, stockSales, barrelSales As Real
6 Dim sales, commission As Real

7 lockPrice = 45.0
8 stockPrice = 30.0
9 barrelPrice = 25.0
10 totalLocks = 0
11 totalStocks = 0
12 totalBarrels = 0

13 Input(locks)
14 While NOT(locks = -1) ' loop condition uses -1 to indicate end of data
15 Input(stocks, barrels)
16 totalLocks = totalLocks + locks
17 totalStocks = totalStocks + stocks
18 totalBarrels = totalBarrels + barrels
19 Input(locks)
20 EndWhile

21 Output("Locks sold: ", totalLocks)
22 Output("Stocks sold: ", totalStocks)
23 Output("Barrels sold: ", totalBarrels)
```