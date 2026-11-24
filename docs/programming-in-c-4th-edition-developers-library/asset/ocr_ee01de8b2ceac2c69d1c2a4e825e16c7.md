```
           break;
default:
           printf ("bad month number\n");
           days = 0;
           break;
       }
       if ( days != 0 )
           printf ("Number of days is %i\n", days);

       if ( aMonth == february )
           printf ("...or 29 if it's a leap year\n");

       return 0;
   }
```

# Program 13.1 Output

Click here to view code image

```
Enter month number: 5
Number of days is 31
```

# Program 13.1 Output (Rerun)

Click here to view code image

```
Enter month number: 2
Number of days is 28
...or 29 if it's a leap year
```

Enumeration identifiers can share the same value. For example, in

Click here to view code image

```
enum switch { no=0, off=0, yes=1, on=1 };
```

assigning either the value no or off to an enum switch variable assigns it the value 0; assigning either yes or on assigns it the value 1.

Explicitly assigning an integer value to an enumerated data type variable can be done with the type cast operator. So if monthValue is an integer variable that has the value 6, for example, the expression

Click here to view code image

```
thisMonth = (enum month) (monthValue - 1);
```

is permissible and assigns the value 5 to thisMonth.

When writing programs with enumerated data types, try not to rely on the fact