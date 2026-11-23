```
smatch m;
if (regex_match(str, m, r)) {
    int year = atoi(m[1].str().c_str());
    int month = atoi(m[2].str().c_str());
    int day = atoi(m[3].str().c_str());
    cout << " Valid date: Year=" << year
         << ", month=" << month
         << ", day=" << day << endl;
} else {
    cout << " * Invalid date! * " << endl;
}
}
```

Code snippet from RegularExpressions/regex_match_dates_2.cpp

In this example there are four elements in the smatch results objects, the full match, and three captured groups:

+   - [0]: the string matching the full regular expression, which is the full date in this example
+   - [1]: the year
+   - [2]: the month
+   - [3]: the day

When you execute this example you can get the following output:

```
Enter a date (year/month/day) (q=quit): 2011/12/01
Valid date: Year=2011, month=12, day=1
Enter a date (year/month/day) (q=quit): 11/12/01
Invalid date:
```

> These date matching examples only check if the date consists of a year (four digits), a month (1-12) and a day (1-31). They do not perform any validation for leap years and so on. If you need that, you have to write code to validate the year, month and day values that are extracted by regex_match(). This validation is not a job for regular expressions, so this is not shown.

# regex_search()

The regex_match() algorithm discussed in the previous section returns true if the entire source string matches the regular expression, false otherwise. It cannot be used to find a matching sub-string in the source string. The regex_search() algorithm allows you to search for a sub-string that matches a certain pattern in a source string. There are six versions of the regex_search() algorithm. The difference between them is in the type of arguments, similar to the six versions of regex_match(). See the Standard Library Reference resource on the website for more details.