It returns the number of rows in the single column:

| SINGLE |
|--------|
| 2      |

This demonstrates that the DECODE function selectively counts results based on matches and nonmatches in the fabricated table of three rows. What it can't do is provide the count of nonmatches.

**Tests 3 and 4** These tests use the DECODE function as an if-then-else block of code. The first, second, and third call parameters work like tests 1 and 2. The thing that’s different with an else condition is that something meaningful is returned when the compared values fail to match.

![](bbox=[0.05, 0.31, 0.1, 0.35])

# TIP

> The mnemonic for an if-then-else block is “four call parameters to the DECODE function.”

This behavior is even better than the results from tests 1 and 2 for selective aggregation. It lets you count matches and nonmatches by using two columns instead of one in the SELECT list. You can count the number of rows in the single column and in the married column, like so:

![](bbox=[0.05, 0.43, 0.1, 0.46])

```
2 (SELECT 'Single' AS marital_status FROM dual
3 UNION ALL
4 SELECT 'Single' AS marital_status FROM dual
5 UNION ALL
6 SELECT 'Married' AS marital_status FROM dual)
7 SELECT COUNT(DECODE(inline.marital_status,'Single',1)) AS Single
8 , COUNT(DECODE(inline.marital_status,'Married',1)) AS Married
9 FROM inline;
```

The two columns now give us this more meaningful result:

| SINGLE | MARRIED |
|--------|---------|
| 2      | 1       |

This demonstrates that you can ask two sides of the same question by putting the results in separate columns. This is a form of SQL transformation.

**Tests 5, 6, and 7** These tests use the DECODE function as if-then-elseif and if-then-elseif-else blocks of code. They act more or less like traditional switch statements, except Oracle doesn’t support fall-through behavior. Fall-through behavior would return a result for the first and every subsequent CASE statement where the conditions were met. The first, second, and third call parameters work like tests 1 through 4, but call parameters 4 and 5, 6 and 7, 8 and 9, and so forth would be cases. The lack of an even number of parameters means there’s no default case. That means an odd number of parameters 5 and above makes a DECODE function into a switch statement without a default condition. Likewise, an even number of parameters 6 and above makes a DECODE function into a switch statement with a default condition.