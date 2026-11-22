```
/*
* Given a month number (1 = January, 2 = February, ...,
* 12 = December ), return the number of days in the month
* (nonleap year).
* Pre: 1 <= monthNumber <= 12
*/
int days_in_month( int month_number )
{
    int ans;
    switch (month_number) {
    case 2: ans = 28; /* February */
        break;
    case 4: /* April */
    case 6: /* June */
    case 9: /* September */
    case 11: ans = 30; /* November */
        break;
    default: ans = 31;
    }
    return ans;
}

/*
* Finds and returns the nth integer in a file.
* Pre: data_file accesses a file of at least n integers (n >= 1).
*/
int nth_item(FILE *data_file, int n)
{
    int i, item;
    for (i = 1; i <= n; ++i)
        fscanf(data_file, "%d", &item);
```