```
24 lockSales = lockPrice*totalLocks
25 stockSales = stockPrice*totalStocks
26 barrelSales = barrelPrice * totalBarrels
27 sales = lockSales + stockSales + barrelSales
28 Output("Total sales: ", sales)
29
30 If (sales > 1800.0)
31 Then
32 commission = 0.10 * 1000.0
33 commission = commission + 0.15 * 800.0
34 commission = commission + 0.20*(sales-1800.0)
35 Else If (sales > 1000.0)
36 Then
37 commission = 0.10 * 1000.0
38 commission = commission + 0.15*(sales-1000.0)
39 Else commission = 0.10 * sales
40 EndIf
41
42 Output("Commission is $", commission)
42 End Commission
```

Figure 10.2 shows the decision-to-decision path (DD-Path) graph of the program graph in Figure 10.1. More compression exists in this DD-Path graph because of the increased computation in the commission problem. Table 10.1 details the statement fragments associated with DD-Paths.

![](bbox=[0.25, 0.49, 0.75, 0.86])

Figure 10.1 Program graph of the commission program.