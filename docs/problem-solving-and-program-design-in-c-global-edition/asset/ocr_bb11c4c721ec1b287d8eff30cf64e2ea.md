# FIGURE 8.18 (continued)

```
string_date_to_nums(const char *date_string, /* input - date to convert */
int *monthp, /* output - month number */
int *dayp, /* output - day number */
int *yearp, /* output - year number */
const char *month_names[]) /* output - names used in date string */
{
char mth_nam[STRSIZE];
int month_index;

sscanf(date_string, "%d%s%d", dayp, mth_nam, yearp);

/* Finds array index (range 0..11) of month name. */
month_index = search(month_names, mth_nam, 12);
*monthp = month_index + 1;
}
```

15 January 1993 = 1/15/1993
15 February 1993 = 2/15/1993
. . .
15 December 2003 = 12/15/2003

This date conversion application is one instance where C's required use of zero as the subscript of an initial array element is rather annoying. If we could have an array with row subscripts 1 . . 12, the conversion from month number to name would be more direct. We have chosen to use a 12-row array and to correct the off-by-one error in the conversion functions. In nums_to_string_date we have
sprintf(date_string, "%d %s %d, day,
month_names[month - 1], year);
and in string_date_to_nums we find the reference
*monthp = month_index + 1;

# EXERCISES FOR SECTION 8.7

# Self-Check

+   1. Consider the following call to sscanf from the string_date_to_nums function.
+   sscanf(date_string, "%d%s%d", dayp, mth_name, yearp);
+   Why is the address-of operator not applied to any of the arguments?