In this example, there are four elements in the smatch results objects:

+   - [0]: the string matching the full regular expression, which is the full date in this example
+   - [1]: the year
+   - [2]: the month
+   - [3]: the day

When you execute this example, you can get the following output:

```
Enter a date (year/month/day) (q-quit): 2011/12/01
Valid date: Year=2011, month=12, day=1
Enter a date (year/month/day) (q-quit): 11/12/01
Invalid date
```

> NOTE These date-matching examples only check if the date consists of a year (four digits), a month (1–12), and a day (1–31). They do not perform any validation for the number of days in a month, or for leap years, and so on. If you need to do that, you have to write code to validate the year, month, and day values that are extracted by regex_match(). If you validate the year, month, and day in code, then the regular expression can be simplified to just match 4 digits for the year, 1 or 2 digits for the month, and 1 or 2 digits for the day:
> regex r("(\\d{4})/(\\d{1,2})/(\\d{1,2})*");

# regex_search()

The regex_match() algorithm discussed in the previous section returns true if the entire source string matches the regular expression, and false otherwise. It cannot be used to find a matching substring. Instead, you need to use the regex_search() algorithm, which allows you to search for a substring that matches a certain pattern. There are six versions of the regex_search() algorithm, and they all have the following form:

```
template...
bool regex_search(InputSequence, MatchResults, RxEx, Flags);
```

All variations return true when a match is found somewhere in the input sequence, and false otherwise. The parameters are similar to the parameters for regex_match().

Two versions of the regex_search() algorithm accept a begin and end iterator as the input sequence that you want to process. You might be tempted to use this version of regex_search() in a loop to find all occurrences of a pattern in a source string by manipulating these begin and end iterators for each regex_search() call. Never do this! It can cause problems when your regular expression uses anchors (^ or $), word boundaries, and so on. It can also cause an infinite loop due to empty matches. Use the regex_iterator or regex_token_iterator as explained later in this chapter to extract all occurrences of a pattern from a source string.