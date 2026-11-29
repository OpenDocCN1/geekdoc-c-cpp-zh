In the next example, formats for three of the columns and expressions in the SELECT clause have been specified. A WHERE clause has been added to the query limiting the report to the arts category books currently stocked by the Bluesky Publishing Company.

```
LIBNAME   bluesky 'C:\mdata\bluesky bookstore';

TITLE1     'Report of value of Art Books in Stock';
TITLE2     'Bluesky Publishing Company';

SELECT       title FORMAT= $40.,
             stock,
             price FORMAT= dollar10.2,
             stock*price as totprice FORMAT= dollar12.2
FROM         bluesky.stock
WHERE        category = 'arts'
ORDER        by totprice;
```

| Report of value of Art Books in Stock | | | |
|---|---|---|---|
| | Bluesky Publishing Company | | |
| | | | |
| title | stock | price | totprice |
| The Ultimate Philosophy | 100 | $9.50 | $950.00 |
| Democracy in America | 55 | $36.00 | $1,980.00 |
| The Underground Economy | 1000 | $14.50 | $14,500.00 |
| Decorative Arts | 1500 | $16.95 | $25,425.00 |

**Tip:** A report title can be specified in a TITLE statement. These titles remain in effect until a new TITLE statement is issued. There are many more reporting options available through ODS. Information on ODS is provided in Chapter 2, “Working with PROC SQL,” and Chapter 8, “PROC SQL Enhancements in Version 9.”

The rules that apply to the application of a format to a column or expression are as follows:

+   * The FORMAT keyword must precede the format specification.
+   * An optional equal sign (=) may be specified after the FORMAT keyword for clarity.