```
LIBNAME bluesky "C:\m\data\bluesky bookstore";
TITLE1 'All general and arts books for which there are orders';
SELECT DISTINCT o.prodcode "Product Code" format=$15.,
       s.category "Category" format=$10.,
       s.title "Title" format=$40.
FROM bluesky.stock s, bluesky.orders o
WHERE o.prodcode = o.prodcode
  AND (s.category = 'arts' OR s.category = 'general')
ORDER BY 2.3;
```

| Product Code | Category | Title |
| :--- | :--- | :--- |
| 300678 | arts | Decorative Arts |
| 300289 | arts | Democracy in America |
| 300456 | arts | The Ultimate Philosophy |
| 300680 | arts | The Underground Economy |
| 600489 | general | Mountaineering Skills |
| 600125 | general | The Maestro |
| 600780 | general | Women Writers |

**Tip:** The use of parentheses is recommended when there are both join expressions and other criteria in a WHERE clause. This is especially true when combinations of AND and OR logical operators are part of the criteria.

In each of the above examples, only two tables have been joined. Both PROC SQL and the DATA step MERGE statement allow for multiple table joins. However, several DATA steps would be required to create such a statement, each preceded by an appropriate PROC SORT.

The next example shows an equijoin between four tables in PROC SQL.. Take careful notice of the join criteria. Two columns of the orders table are used in the joins. The stock and orders tables are joined by product code (prodcode) and the orders and client tables are joined by the client number (clientno) in the same statement.