+   Print the contents of each column used as an argument in the nested function query. After you have checked the results, you can rerun the query without the extra columns.

+   Determine the range of values that should be returned by the nested function.

# ## Special single functions

# ### Coalesce function

The SAS COALESCE function is unique to the SAS SQL procedure. The COALESCE function returns the first nonmissing value found in a column that is included its argument list. It accepts any number of columns or expressions as arguments, but each must be of the same data type. It has the following general form:

```
SELECT COALESCE(<font color="#0000ff">argument1</font>, <font color="#0000ff">argument2</font>...<font color="#0000ff">argument3</font>...)
```

The next example shows a COALESCE function applied to several columns in the *address* table.

```
LIBNAME bluesky "C:\mydata\bluesky bookstore\";
```

```
SELECT city "City", state "State", country "Country",
     coalesce(city, state, country) "Coalesce result"
FROM   bluesky.address;
```

| City | State | Country | Coalesce result |
|---|---|---|---|
| Austin | TX | USA | Austin |
| Chicago | IL | USA | Chicago |
| Cambridge | | UK | Cambridge |
| Singapore | | Singapore | Singapore |
| Adelaide | | Australia | Adelaide |
| Berlin | | Germany | Berlin |
| Paris | | France | Paris |
| Vancouver | BC | Canada | Vancouver |

**Tip:** If all of the column or expression values are SAS missing values, the COALESCE function returns a null or missing value.