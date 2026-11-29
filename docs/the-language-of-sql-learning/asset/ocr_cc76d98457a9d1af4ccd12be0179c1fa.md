# The Searched CASE Format

The general format for the searched CASE expression is:

```
~~~
CASE
WHEN condition1 THEN result1
WHEN condition2 THEN result2
(repeat WHEN-THEN any number of times)
[ELSE DefaultResult]
END
~~~
```

The equivalent of the preceding SELECT statement using this second format is:

```
~~~
SELECT
CASE
WHEN CategoryCode = 'F' THEN 'Fruit'
WHEN CategoryCode = 'V' THEN 'Vegetable'
ELSE 'Other'
END AS 'Category',
Description
FROM Groceries
~~~
```

The data retrieved from this statement is identical to the first simple CASE format. Notice the subtle differences, however. In the simple format, the column name to be evaluated is placed after the CASE keyword, and the expression following the WHEN is a simple literal value. In the searched format, a column name to be evaluated is not placed next to the CASE keyword. Instead, this format allows for a more complex conditional expression to be specified following the WHEN keyword.

In the previous example, either format of the CASE clause can be used and will produce the same result. Let's now look at another example for which only the searched CASE format yields the desired result. This example will be taken from this data:

| GroceryID | Fruit | Vegetable | Spice | Beverage | Description |
|---|---|---|---|---|---|
| 1 | X |  |  |  | Apple |
| 2 | X |  |  |  | Orange |
| 3 |  |  | X |  | Mustard |
| 4 |  | X |  |  | Carrot |
| 5 |  |  |  | X | Water |

In this situation, rather than containing a single CategoryCode column, the table has multiple columns to indicate the type of product. For example, a value of X in the Fruit column is used to indicate that the product is a fruit. As such, it would be impossible to use the simple format of the CASE expression to evaluate this data. The simple format works only with an analysis of a single column. Using the searched format, a CASE expression that handles this type of data is: