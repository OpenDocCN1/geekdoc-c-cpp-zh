```
input Description $char30.;
Position = prxmatch(Pattern, Description);
if Position then OrderType = prxparen(Pattern);
datalines;
Order placed on Internet
Retail order
Store 123: Retail purchase
Spring catalog order
Order from specialty catalog
Internet order
Web order
San Francisco store purchase
;
title "Listing of Data Set PAREN";
proc print data=paren noobs;
run;
```

# Explanation

Thanks to Jason Secosky at SAS for this example. Here you are inspecting a description to determine an order type. To make it more interesting, either Retail or Store orders are type 1, Catalog orders are type 2, and Internet or Web orders are type 3. Since each of these descriptions are placed in parentheses (without a \\ in front of it) each of these descriptions defines a capture buffer—Retail or Store = 1, Catalog = 2, and Internet or Web = 3. The PRXPAREN function returns the value (1, 2, or 3) of the capture buffer that was matched.

Here is the output:

| Pattern | Description | Position | Order Type |
|---|---|---|---|
| 1 | Order placed on Internet | 17 | 3 |
| 1 | Retail order | 1 | 1 |
| 1 | Store 123: Retail purchase | 1 | 1 |
| 1 | Spring catalog order | 8 | 2 |
| 1 | Order from specialty catalog | 22 | 2 |
| 1 | internet order | 1 | 3 |
| 1 | Web order | 1 | 3 |
| 1 | San Francisco store purchase | 15 | 1 |