Because the value of null is unknown, any arithmetic calculation using a null will return a null. This makes a lot of sense because the results of a calculation using a null are not determinable. This is sometimes referred to as the propagation of nulls because when a null value is used in a calculation or an expression, it propagates a null value. For example, if a null is added to a known value, then the result is a null value.

# Arithmetic and Missing Data

In SAS, a numeric data type containing a null value (absence of any value) is represented with a period (.). This representation indicates that the column has not been assigned a value. A null value has no value and is not the same as zero. A value consisting of zero has a known quantity as opposed to a null value that is not known and never will be known.

If a null value is multiplied with a known value, the result is a null value represented with a period (.). In the next example, when UNITS and UNITCOST both have known values, their product will generate a known value, as illustrated below.

# SQL Code

```
PROC SQL;
   SELECT CUSTNUM,
          PRODNUM,
          UNITS,
          UNITCOST,
          UNITS * UNITCOST AS Total FORMAT=DOLLAR12.2
   FROM PURCHASES
   ORDER BY Total;
QUIT;
```