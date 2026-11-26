variable by 1, resulting in values of 5, 4, 3, 2, and 1. The following brief examples show you the syntax.

```
DO index-variable=5 to 1 by <-1;
...more SAS statements...
END;
```

When you use a negative BY clause value, the start value must always be greater than the stop value in order to decrease the index variable during each iteration.

```
DO index-variable=5 to 1 by <-1;
...more SAS statements...
END;
```

# Specifying a Series of Items

You can also specify how many times a DO loop executes by listing items in a series.

```
Syntax, DO loop with a variable list:
DO index-variable=value1, value2, value3... ;
...more SAS statements...
END;
values can be character or numeric.
```

When the DO loop executes, it executes once for each item in the series. The index variable equals the value of the current item. You must use commas to separate items in the series.

To list items in a series, you must specify one of the following, as shown in the syntax:

+   • all numeric values.
+   DO index-variable=2,5,9,13,27;
+   ...more SAS statements...
+   END;

+   • all character values, which are enclosed in quotation marks.
+   DO index-variable='MON', 'TUE', 'WED', 'THR', 'FRI';
+   ...more SAS statements...
+   END;

+   • all variable names. The index variable takes on the values of the specified variables.
+   DO index-variable=win,place,show;
+   ...more SAS statements...
+   END;

Variable names must represent either all numeric or all character values. Do not enclose variable names in quotation marks.