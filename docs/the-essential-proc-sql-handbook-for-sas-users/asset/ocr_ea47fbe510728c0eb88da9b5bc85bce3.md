**SAS log:**

```
```
1934  %put Clients = &client1, &client2, &client3, &client4, &client5,
&client6;
Clients = 3007, 7008, 8003, 8003, 4008, 4008
```
```

**Tip:** When referencing a numbered list of macro variables in a %PUT statement, it is necessary to list each macro variable explicitly.

# ## Single macro variable storing all values in a column

General form:

```
```
SELECT <DISTINCT> column<expression <column|expression...>
INTO   : macro-variable separated by 'character(s)' <NOTRIM>
       <, ...>
FROM   <libref.>table <alias>;
```
```

# ### Guidelines

+   - All of the rows in the column are stored in a single macro variable. The values in the macro variable are stored as a list with the indicated character(s) used to separate one from another.
+   - A SELECT statement may include several multivalue single macro variables.
+   - Multivalue single macro variables may be combined with other forms of macro variables.
+   - The DISTINCT option can be applied to the SELECT clause resulting in only unique column or expression values stored in the macro variable list.
+   - By default, leading and trailing blanks are trimmed before they are stored in the macro variable.
+   - The NOTRIM option can be applied to the values of one column prior to storage in the macro variable and not to other columns listed in the SELECT clause.

Any character can be used as a separator between the values. The next example shows two single macro values. Each of the macro variables store the column value for each row in the table selected by the query. The %PUT statement causes the results to be written to the SAS log, as shown.