As shown previously, if you use an integer as part of your WHERE clause, quotation marks are not required. Quotation marks are required around strings, however, and the same rules apply with regard to escaping characters as you learned in the section on INSERT.

# Using Operators in WHERE Clauses

You've used the equal sign (=) in your WHERE clauses to determine the truth of a condition—that is, whether one thing is equal to another. You can use many types of operators, with comparison operators and logical operators being the most popular types. Table 17.1 lists the comparison operators and their meanings.

# TABLE 17.1 Basic Comparison Operators and Their Meanings

| Operator | Meaning |
|---|---|
| = | Equal to |
| != | Not equal to |
| <= | Less than or equal to |
| < | Less than |
| >= | Greater than or equal to |
| > | Greater than |

There's also a handy operator called BETWEEN, which is useful with integer or date comparisons because it searches for results between a minimum and maximum value. Here's an example:

```
SELECT * FROM grocery_inventory WHERE
item_price BETWEEN 1.50 AND 3.00;
```

Here are the results:

| id | item_name | item_desc | item_price | curr_qty |
|---|---|---|---|---|
| 2 | Bunches of Grapes | Seedless grapes. | 2.99 | 500 |
| 3 | Bottled Water (6-pack) | 500ml spring water. | 2.29 | 250 |

2 rows in set (0.00 sec)

Other operators include logical operators, which enable you to use multiple comparisons within your WHERE clause. The basic logical operators are AND and OR. When you use AND, all