
## Adding Subtotals with ROLLUP

In the previous chapter, we showed how to use the GROUP BY clause to group data together. Often when data is grouped together, some columns might be aggregated to provide a sum of values in that column. To revisit this scenario, let's begin with the following data that shows the current inventory of a few products.

| InventoryID | Category | Subcategory | Product | Quantity |
|---|---|---|---|---|
| 1 | Furniture | Chair | Red Armchair | 3 |
| 2 | Furniture | Chair | Green Armchair | 2 |
| 3 | Furniture | Desk | Blue Computer Desk | 4 |
| 4 | Paper | Copy | White Copy Paper | 5 |
| 5 | Paper | Copy | Pink Copy Paper | 2 |
| 6 | Paper | Notebook | White Notebook Paper | 4 |

In this example, each product is broken down by category and subcategory. For example, the Furniture category includes Chair and Desk subcategories. The following SELECT statement groups this data by Category and Subcategory, and sums the quantity for each group.

```sql
SELECT
Category,
Subcategory,
SUM(Quantity) AS 'Quantity'
FROM Inventory
GROUP BY Category, Subcategory
ORDER BY Category, Subcategory
```

The resulting output is:

| Category | Subcategory | Quantity |
|---|---|---|
| Furniture | Chair | 5 |
| Furniture | Desk | 4 |
| Paper | Copy | 7 |
| Paper | Notebook | 4 |

So far, all is well. But what if we also want to see subtotals for each category and a final total at the end? In other words, in addition to the grouped data, we would like a subtotal row every time a category changes, and a final row at the end that sums all the quantities. This can be accomplished by use of a ROLLUP keyword in the GROUP BY clause, as follows:

```sql
SELECT
Category,
Subcategory,
SUM(Quantity) AS 'Quantity'
FROM Inventory
GROUP BY ROLLUP(Category, Subcategory)
```

The keyword ROLLUP is an extension to the GROUP BY clause that creates subtotal and total rows. The output of the above statement is:

| Category | Subcategory | Quantity |
|---|---|---|
| Furniture | Chair | 5 |
| Furniture | Desk | 4 |
| Furniture | NULL | 9 |
| Paper | Copy | 7 |
| Paper | Notebook | 4 |
| Paper | NULL | 11 |
| NULL | NULL | 20 |

As seen, three subtotal and total rows have been added to the original four rows. These rows have the keyword NULL in either the Category or Subcategory columns. The first subtotal row is the third row, displaying a quantity of 9 for the Furniture category. The Subcategory is shown as NULL because we are showing only a subtotal for the category. The second of the subtotal rows is the sixth row, which summarizes the Paper category, indicating that there are 11 paper items. The final row is a total column that sums all items in all categories, indicating that we have 20 total items in inventory.

Note that the NULL that appears in the output is somewhat different from the NULL values we've seen previously. In this case, the NULL is merely a placeholder that indicates that a ROLLUP has been applied.

The previous statement did not include an ORDER BY clause. Without an ORDER BY, the subtotal and total rows always appear after each category. Let's now add an ORDER BY to the statement to see the difference:

```sql
SELECT
Category,
Subcategory,
SUM(Quantity) AS 'Quantity'
FROM Inventory
GROUP BY ROLLUP(Category, Subcategory)
ORDER BY Category, Subcategory
```

The output is:

| Category | Subcategory | Quantity |
|---|---|---|
| NULL | NULL | 20 |
| Furniture | NULL | 9 |
| Furniture | Chair | 5 |
| Furniture | Desk | 4 |
| Paper | NULL | 11 |
| Paper | Copy | 7 |
| Paper | Notebook | 4 |

As you can see, the ORDER BY clause changes the location of the subtotal and total rows. They now appear before rather than after each category. This is because NULL values are the lowest possible value, so they appear first in the sorted sequence.

It's plain to see that the use of the NULL values in the above examples is somewhat obtuse and difficult to interpret. We'll now show how to convert those NULL values to something more meaningful. This is accomplished via a function called GROUPING. This is a special aggregate function that works in conjunction with the ROLLUP keyword. As will be seen in the next section, GROUPING also works with the CUBE keyword. The following example adds two columns that make use of the GROUPING function. To make things simpler, we'll remove the ORDER BY clause.

```sql
SELECT
Category,
Subcategory,
SUM(Quantity) AS 'Quantity',
GROUPING(Category) AS 'Category Grouping',
GROUPING(Subcategory) AS 'Subcategory Grouping'
FROM Inventory
GROUP BY ROLLUP(Category, Subcategory)
```

The output is:

| Category | Subcategory | Quantity | Category Grouping | Subcategory Grouping |
|---|---|---|---|---|
| Furniture | Chair | 5 | 0 | 0 |
| Furniture | Desk | 4 | 0 | 0 |
| Furniture | NULL | 9 | 0 | 1 |
| Paper | Copy | 7 | 0 | 0 |
| Paper | Notebook | 4 | 0 | 0 |
| Paper | NULL | 11 | 0 | 1 |
| NULL | NULL | 20 | 1 | 1 |

Let's examine the output to see what the GROUPING function accomplishes. This function has a single argument, which is the name of the column to be examined, and it returns either a 0 or a 1. A 1 means that this row contains a subtotal or total, as specified by the same column in the ROLLUP in the GROUP BY clause. In this example, the ROLLUP is on Category and Subcategory. So the Grouping function on Subcategory returns a 1 if this row provides a subtotal for Subcategory. The function returns a 0 if it is not a subtotal row for the specified column. As you can see, the third row in the preceding output has a NULL in the Subcategory column, and a corresponding value of 1 in the Subcategory Grouping column.

Now that we've seen what the GROUPING function does, let's put it to good use. In the next example, we'll introduce a CASE statement to translate the result of the GROUPING function to a more meaningful label.

```sql
SELECT
  ISNULL(Category,'') AS 'Category',
  ISNULL(Subcategory,'') AS 'Subcategory',
  SUM(Quantity) AS 'Quantity',
  CASE WHEN GROUPING(Category) = 1 THEN 'Grand Total'
       WHEN GROUPING(Subcategory) = 1 THEN 'Subtotal'
       ELSE '' END AS 'Subtotal/Total'
FROM Inventory
GROUP BY ROLLUP(Category, Subcategory)
```

This produces the following output:

| Category | Subcategory | Quantity | Subtotal/Total |
|---|---|---|---|
| Furniture | Chair | 5 | |
| Furniture | Desk | 4 | |
| Furniture | | 9 | Subtotal |
| Paper | Copy | 7 | |
| Paper | Notebook | 4 | |
| Paper | | 11 | Subtotal |
| | | 20 | Grand Total |

The ISNULL function in the Category and Subcategory columns suppresses the printing of the word NULL. The CASE statement in the new Subtotal/Total column uses the GROUPING function to print either “Subtotal” or “Grand Total” in the column if the Quantity is a Subtotal or Grand Total.

There’s still more that can be done to make the display a little more understandable. In the following example, we’ve moved the CASE statement to the first column.

```sql
SELECT
  CASE
    WHEN GROUPING(Category) = 1 THEN 'GRAND TOTAL'
    WHEN GROUPING(Subcategory) = 1 THEN 'SUBTOTAL'
    ELSE ISNULL(Category,'') END AS 'Category',
  ISNULL(Subcategory,'') AS 'Subcategory',
  SUM(Quantity) AS 'Quantity'
FROM Inventory
GROUP BY ROLLUP(Category, Subcategory)
```

Now the output is:

| Category | Subcategory | Quantity |
|---|---|---|
| Furniture | Chair | 5 |
| Furniture | Desk | 4 |
| SUBTOTAL | | 9 |
| Paper | Copy | 7 |
| Paper | Notebook | 4 |
| SUBTOTAL | | 11 |
| GRAND TOTAL | | 20 |

As seen, the `CASE` statement under the Category column prints the words SUBTOTAL or TOTAL, if the corresponding quantity is a subtotal or total. The `GROUPING` function is used to make this determination.

### Database Differences: MySQL

MySQL has a slightly different format for the ROLLUP keyword. The equivalent of this SQL Server line:

```sql
GROUP BY ROLLUP(Category, Subcategory)
```

in MySQL is:

```sql
GROUP BY Category, Subcategory WITH ROLLUP
```

MySQL doesn't allow an ORDER BY clause if WITH ROLLUP is used. Also, MySQL doesn't support the GROUPING function.

## Adding Subtotals with CUBE

Rollups work well in situations where the data has a hierarchical structure. In the previous example, there was a natural hierarchy from category to subcategory. As such, you can think of drilling down from category to subcategory. The ROLLUP keyword provides subtotals on each category and a total at the end.

However, there are other situations in which the data is not hierarchical, but where we still want to add subtotal rows. To illustrate that scenario, let's look at the following data.

| SalesDate | CustomerID | State | Channel | SalesAmount |
| :--- | :--- | :--- | :--- | :--- |
| 4/1/2017 | 101 | NY | Internet | 50 |
| 4/1/2017 | 102 | NY | Retail | 30 |
| 4/1/2017 | 103 | VT | Internet | 120 |
| 4/2/2017 | 145 | VT | Retail | 90 |
| 4/2/2017 | 180 | NY | Retail | 300 |
| 4/2/2017 | 181 | VT | Internet | 130 |
| 4/2/2017 | 182 | NY | Internet | 520 |
| 4/2/2017 | 184 | NY | Retail | 80 |

This data shows sales by customer and date, indicating the state and channel of the sale. In this example, there are only two states, NY and VT, and two channels, Internet and Retail. Let's say that we're interested in learning total sales by state and channel. Even though we have sales from multiple customers on multiple dates, we don't have a need to aggregate by customer or date at this moment. We can view total sales by state and channel with this statement:
