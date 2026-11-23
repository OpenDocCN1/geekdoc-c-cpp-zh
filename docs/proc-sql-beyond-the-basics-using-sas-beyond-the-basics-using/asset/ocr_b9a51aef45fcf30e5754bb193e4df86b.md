Note: One way to determine the frequency of product type (PRODTYPE) values is to submit the following code:

```
PROC SQL;
SELECT PRODTYPE, COUNT (PRODTYPE) AS Product_Frequency
FROM PRODUCTS
GROUP BY PRODTYPE;
QUIT;
```

# Results

| Product Type | Product_Frequency |
|---|---|
| Laptop | 1 |
| Phone | 3 |
| Software | 4 |
| Workstation | 2 |

With the frequencies determined, the list of conditions can be specified in that order. In this way, fewer resources are spent locating frequently occurring values because it has to perform fewer steps to return a value of TRUE. It is also important to remove duplicate values in the constant list because the first identified duplicate value will automatically return a value of TRUE, which results in the second occurrence of the duplicate value being ignored.

The next query illustrates logic conditions that could require more processing resources because the first condition “LAPTOP” occurs less frequently than the value “SOFTWARE”. Consequently, the SQL processor needs to expend more resources to process the second condition in order to find a match of TRUE being returned.

# SQL Code (Less Efficient)

```
PROC SQL STIMER;
SELECT *
FROM PRODUCTS
WHERE UPCASE (PRODTYPE) IN (’LAPTOP’, ’SOFTWARE’);
QUIT;
```