that subsets based on a discriminating variable results in a smaller subset than a WHERE expression that references a non-discriminating variable (a variable that has only two values, for example, gender does not make a good variable on which to create an index).

+   To reduce the number of I/O operations that are performed when you create an index, first sort the data by the key variable. Then, to improve performance, maintain the data file in sorted order by the key variable.

Note: If you choose not to use an index and the data set is large, it is still more efficient to sort the data set on the variable(s) that are specified in the WHERE statement.

+   Consider how often your applications use an index. An index must be used often in order to compensate for the resources that are used in creating and maintaining it.

+   Consider the cost of an index for a data file that is frequently changed.

+   When you create an index to process a WHERE expression, do not try to create one index that is used to satisfy all queries.

Consider three sample queries to see how you can apply the guidelines that are listed in the previous section. These queries illustrate the effect of one factor—the size of the subset relative to the size of the data set—on the choice of an access method. For each query, you will learn:

+   which access method SAS is likely to select

+   whether you could improve performance by creating an index.

# Example: Selecting Subsets of Various Sizes from Data Sets of Various Sizes

Suppose you are working with the following two data sets, each of which contains information about a company's orders:

| Data Set Name | Pages | Observations |
|---|---|---|
| Company.Orders_large | 285,500 | 19,033,380 |
| Company.Orders_small | 2 | 140 |

You want to create queries to generate three subset detail reports, one for each of the following types of subsets:

+   small subset from a large data set

+   large subset from a large data set

+   small subset from a small data set.

In all three queries, the WHERE expression specifies the variable Order_Date. You know that this variable will be used frequently in queries for the company, and that it is a discriminating variable. According to the guidelines in the previous section, these are both criteria for creating an index on the variable. However, there is currently no index defined on this variable in either data set.