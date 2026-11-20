Program:

```
/* To display the names of those employees whose tenure is greater than equal to 3 years */
```

# #include <stdio.h>#include <stdlib.h>

# #define NOOFEMP 5 struct date

```
{
int day, month, year;
};
int check_date (struct date *dt);
int main()
{
struct employee
{
int code;
char emp_name [20];
struct date doj;
};
struct employee emp [NOOFEMP];
int i, chkdt;
struct date curr;
printf ("\nEnter current date:");
chkdt = check_date (&curr);
if (chkdt == 0)
{
printf ("\nImproper date entered");
exit (0);
```