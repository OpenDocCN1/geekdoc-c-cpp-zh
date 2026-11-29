The next example shows a SELECT statement that contains a character function LENGTH and a numeric function INT. In each case, the function argument is of the wrong data type. The PUT function, which converts numeric data into character form, is nested with the LENGTH function. A LEFT function is added to the character version of the stock value to left justify the values in the report. The INPUT function, which converts character data into numeric form, is nested with the INT function. The SELECT statement contains columns that provide intermediate information in the process. Notice that a COMPRESS function is required to ensure that all leading blanks are eliminated before evaluating the LENGTH function. A PUT function will pad all numeric values with blanks to the length of the supplied character format. In this example, the stock value is converted to a character string with a length of 10.

```
```
LIBNAME bluesky 'C:\\mydata\\bluesky bookstore\\';

SELECT stock "Numeric Stock value",
       left(put(stock,10.)) "Text Stock value" format=$7.,
       length(put(stock,10.)) "Length of Stock value w/o
compression",
       length(compress(put(stock,10.),' ')) "Length of Stock
value",
       scan(isbn,3,'-') "Part of Text ISBN" format= $10.,
       input(scan(isbn,3,'-'),4.2) "Numeric ISBN",
       int(input(scan(isbn,3,'-'),4.2)) "Integer portion of
ISBN"
FROM       bluesky.stock
WHERE      category = 'general';
```
```

| Numeric Stock value | Text Stock value | Length of Stock value w/o compression | Length of Stock value | Part of Text ISBN | Numeric ISBN | Integer portion of ISBN |
|---|---|---|---|---|---|---|
| 1000 | 1000 | 10 | 4 | 4578 | 45.78 | 45 |
| 1000 | 1000 | 10 | 4 | 3468 | 34.68 | 34 |
| 398 | 398 | 10 | 3 | 2390 | 23.9 | 23 |
| 200 | 200 | 10 | 3 | 3278 | 32.78 | 32 |
| 100 | 100 | 10 | 3 | 3007 | 30.07 | 30 |

PROC SQL does not perform an implicit conversion of function arguments. Two special functions are available to assist in the conversion of variables from character to numeric and vice versa.