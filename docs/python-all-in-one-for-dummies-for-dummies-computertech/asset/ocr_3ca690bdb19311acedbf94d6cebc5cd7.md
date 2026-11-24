```
except IndexError:
    full_name = last_name = first_name = ""
    # Birth year integer, zero for empty string.
    birth_year = int(row[1] or 0)
    # date_joined is a date.
    try:
        date_joined = dt.datetime.strptime(row[2], "%m/%d/%Y").date()
    except ValueError:
        date_joined = None
    print(first_name, last_name, birth_year, date_joined)
print("Done!")
```

Here is the output from this code, which now prints first_name, last_name, birth_year, and date_joined with each pass through the data rows in the table:

```
Annie Angst 1962 2011-01-11
Barry Bonanzas 1973 2012-02-11
Sandy Schadenfreude 2004 2003-03-03
Wanda Weltchmerz 1990 1994-04-24
Mindy Malaise 2006 2006-05-05
Ollie O'Possum 1997 1997-07-27
0 None
Pamela Pusillanimity 1979 2008-08-08
Done!
```

# Converting to Boolean

The fourth column, row[3] in each row contains TRUE or FALSE. Excel uses all uppercase letters like this, and that is automatically carried over to the CSV file when saving as CSV in Excel. Python uses initial caps, True and False. Python has a simple bool() function for making this conversion. And it won't bomb when it hits an empty cell ... it just considers that cell False. So this conversion can be as simple as this:

```
is_active is a Boolean, automatically False for empty string.
is_active=bool(row[3])
```

# Converting to floats

The fifth column in each row contains the balance, which is a dollar amount. In Python, you want this to be a float. But there's a problem right off the bat. Python floats can't contain a dollar sign ($) or a comma (,). So the first thing you need to do is remove those from the string. Also, you can't have any accidental leading or