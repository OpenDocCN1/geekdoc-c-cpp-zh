| Client | Country | Client Category |
| :--- | :--- | :--- |
| 2010 | USA | Discount = 7% |
| 2010 | USA | Discount = 7% |
| 2010 | USA | Discount = 7% |
| 2010 | USA | Discount = 7% |
| 8003 | Canada | Discount = 5% |
| 1001 | USA | No discount |
| 2010 | USA | Discount = 7% |

**Tip:** Another way to eliminate the duplicate rows in the result set in the above example is to add a DISTINCT keyword to the first SELECT expression. In some cases, a DISTINCT keyword has to be added to more than one of the SELECT expressions. Using UNION instead of UNION ALL is a much simpler way to ensure unique rows in your result set.

# ## OUTER UNION operator

General form:

```
OUTER UNION <CORRESPONDING|C Orr>
```

An outer union combines information from two or more tables in much the same way as the UNION operator. However, with an outer union all rows meeting the criteria of the SELECT expressions are concatenated and included in the output. Columns selected from each table are reported separately unless the CORR keyword is added.

**Tip:** The ALL keyword does not apply to the OUTER UNION operation.

In order to show how these set operators differ, the next example includes the same SELECT statement shown in the previous section, but the CASE expression has been excluded. The OUTER UNION operator has replaced the UNION operator. The reported client numbers are the same as those obtained through the UNION operation; however, they are organized differently. The first two columns of the report show the data retrieved from the orders table while the next two columns contain the data retrieved