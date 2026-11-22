You would see something like this when you expand beyond a single column, which has been limited to the first three months of the year and the first two rows of data:

| Transaction | Jan | Feb | Mar |
|---|---|---|---|
| 10-12-551234 | 2,671.20 | 4,270.74 | 5,371.02 |
| 10-14-551234 | -690.06 | -1,055.76 | -1,405.56 |

The value passed to the SUM function is all rows that meet the selectivity criteria. The criteria are the result of a CASE and nested CASE operator. The business result is the total expense grouped by the transaction account number. The LPAD function right-aligns the string returned by the TO_CHAR function, which formats the number always to have two decimal places, even when it's zero cents.

Line 5 could be replaced by the following to capture a first-quarter result:

```
5 WHEN EXTRACT(MONTH FROM transaction_date) IN (1,2,3) AND
```

Moreover, you could generate a year-to-date report or year-end report for a completed year by eliminating the validation criterion for the month.

# Join Results

You can join tables (logical structures that store physical data) or views (logical structures that store directions on how to find data stored in other views or tables) into larger result sets. Views can be subsets of tables, filtered to show only some columns and rows. Views can also be the result sets combined from two or more tables or views. You combine tables through join operations.

Although joins in procedural programming languages would involve an outer loop and an inner loop to read two sets into memory, SQL doesn't have loops. As a set-based declarative language, SQL operates like an automatic transmission that hides the clutch and gear-changing process. Imperative languages, on the other hand, are like standard transmissions. Imperative languages require the developer to master the nature of manually switching gears. Managing the clutch and gears would be equivalent to writing outer and inner loops and conditional logic to join the results from two sets into one. SQL joins hide the complexity by letting the developer state what he or she wants without specifying the implementation details.

You can perform several types of joins in SQL. They can be organized into an abstract Unified Modeling Language (UML) inheritance diagram, which is a hierarchy, as shown in Figure B-13. This type of hierarchy is also known as an inverted tree. The top of the hierarchy is the root node and the bottom nodes are the leaf nodes. The root node is the parent node and is not derivative of any other node. Nodes below the root (or parent) node are its child nodes. Leaf nodes aren't parents yet but may become so later; they are child nodes. Nodes between the root and leaf nodes are both parent and child nodes.

Inheritance trees indicate that the most generalized behaviors are in the root node and the most specialized behaviors are in child nodes. The inheritance tree tells us the following:

+   A cross join is the most generalized behavior in joins, and it inherits nothing but implements the base behaviors for join operations in a set-based declarative language.

+   An inner join is the only child of a cross join, and it inherits the behaviors of a cross join and provides some additional features (specialized behaviors) by extending the parent class's behaviors.