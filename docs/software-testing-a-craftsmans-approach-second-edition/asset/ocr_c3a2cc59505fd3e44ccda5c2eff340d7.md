# 2.4.3 Implementation

```
Program Commission (INPUT,OUTPUT)
'
Dim locks, stocks, barrels As Integer
Dim lockPrice, stockPrice, barrelPrice As Real
Dim totalLocks,totalStocks,totalBarrels As Integer
Dim lockSales, stockSales, barrelSales As Real
Dim sales,commission : REAL
'
lockPrice = 45.0
stockPrice = 30.0
barrelPrice = 25.0
totalLocks = 0
totalStocks = 0
totalBarrels = 0
'
Input(locks)
While NOT(locks = -1) ' Input device uses -1 to indicate end of data
    Input(stocks, barrels)
    totalLocks = totalLocks + locks
    totalStocks = totalStocks + stocks
    totalBarrels = totalBarrels + barrels
    Input(locks)
EndWhile
Output("Locks sold: "; totalLocks)
Output("Stocks sold: "; totalStocks)
Output("Barrels sold: "; totalBarrels)
'
lockSales = lockPrice*totalLocks
stockSales = stockPrice*totalStocks
barrelSales = barrelPrice * totalBarrels
sales = lockSales + stockSales + barrelSales
Output("Total sales: "; sales)
'
If (sales > 1800.0) Then
    commission = 0.10 * 1000.0
    commission = commission + 0.15 * 800.0
    commission = commission + 0.20*(sales-1800.0)
Else If (sales > 1000.0) Then
    commission = 0.10 * 1000.0
    commission = commission + 0.15*(sales-1000.0)
Else commission = 0.10 * sales
EndIf
Output("Commission is $",commission)
'
End Commission
```

# 2.5 The SATM System

To better discuss the issues of integration and system testing, we need an example with larger scope. The automated teller machine described here is a refinement of that in Topper (1993); it contains an interesting variety of functionality and interactions that typify the client side of client–server systems.