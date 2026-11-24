```
# Birth year integer, zero for empty string.
birth_year = int(row[1] or 0)
# Date_joined is a date.
try:
    date_joined = dt.datetime.strptime(row[2], "%m/%d/%Y").date()
except ValueError:
    date_joined = None
print(first_name, last_name, birth_year, date_joined)
print('Done!')
```

Here is the output from this code, which now prints first_name, last_name, birth_year, and date_joined with each pass through the data rows in the table:

```
Annie Angst 2002 2011-01-11
Barry Bonanas 1973 2012-02-11
Sandy Schadenfreude 2004 2003-03-03
Wanda Weltmeister 1995 1994-04-24
Mindy Malaisie 2006 2005-05-05
Ollie O'Possum 1987 1997-07-27
0 None
Pamela Pusillanimity 1979 2008-08-08
Done!
```

# Converting to Boolean

The fourth column, row[3] in each row, contains TRUE or FALSE, or possibly nothing at all. Excel uses all uppercase letters for True and False, which are automatically carried over to the CSV file when saving as CSV in Excel. To convert to a Boolean, set is_active to True if the fourth column contains TRUE. Otherwise, set is_active to False. Here is a comment and some code you can add to accomplish that:

```
# is_active is a Boolean. Convert TRUE to True, anything else to False.
is_active = True if row[3] == 'TRUE' else False
```

So after the line of code executes, the Python is_active variable contains a Boolean True if row contained TRUE. Otherwise, is_active is set to False if the row contained FALSE or nothing.

# Converting to floats

The fifth column in each row contains the balance, which is a dollar amount. In Python, you want the dollar amount to be an actual numeric value, so you can do math. The float data type is good because you can include decimal points for the pennies. But there's one potential snag. Python floats can't contain a currency