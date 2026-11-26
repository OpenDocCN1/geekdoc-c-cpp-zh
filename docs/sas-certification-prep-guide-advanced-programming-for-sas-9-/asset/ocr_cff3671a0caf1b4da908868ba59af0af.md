The IDXWHERE=YES data set option tells SAS to use the best available index, even if the index does not optimize performance.

+   8. Which of the following is false regarding the use of an index?
+   a. Equijoins can be performed without internal sorts.
+   b. Indexes provide fast access to a small subset of data.
+   c. Indexes can be created for numeric columns only.
+   d. Indexes can enforce uniqueness.

Correct answer: c

Indexes can be created on either character or numeric columns.

+   9. Using an index is not likely to optimize a PROC SQL query in which of the following situations?
+   a. The query contains an IN subquery that references the key column.
+   b. The key column is specified in a WHERE clause expression that contains a comparison operator, the TRIM or SUBSTR function, the CONTAINS operator, or the LIKE operator.
+   c. The query is an equijoin, and all the columns in the join expression are indexed in one of the tables being joined.
+   d. The key column is specified only in a SELECT clause.

Correct answer: d

Using an index will optimize specific classes of PROC SQL queries. A query in which the key column is specified only in a SELECT clause is not one of these queries.

+   10. Which of the following is false regarding the IDXNAME= data set option?
+   a. The specified index must exist.
+   b. The specified index must be suitable by having at least its first or only column match a condition in the WHERE expression.
+   c. The option allows you to create and name an index on the table.
+   d. The option directs SAS to use an index that you specify.

Correct answer: c

The IDXNAME= data set option directs PROC SQL to use an index that you specify. The specified index must exist and must be suitable by having at least its first or only column match the condition in the WHERE expression.

1. Which of the following statements is false regarding a PROC SQL view?