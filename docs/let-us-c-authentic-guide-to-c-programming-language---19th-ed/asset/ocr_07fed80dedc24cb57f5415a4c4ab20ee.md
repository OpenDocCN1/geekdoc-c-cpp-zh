```
const float *pfloat ;
const float *qfloat ;
pfloat = ( float * ) p ;
qfloat = ( float * ) q ;
if ( *pfloat > *qfloat )
    return 1 ;
else if ( *pfloat < *qfloat )
    return -1 ;
else
    return 0 ;
}
```

Here is the output of the program...

```
18 21 23 23 29 37 43 55 67 87
0.21 1.20 1.23 2.90 5.30 5.80 6.70 8.11
```

Now you can try your hand at defining a structure to represent a date and then using it to sort 10 dates in reverse chronological order using qsort( ) function.

# Some Interesting Limits

Did it ever occur to you as to how many maximum nested parentheses can be used in an expression or how many nested loops or function calls are we allowed to make? Well, we usually believe that there may not be an upper limit on these, because rarely are these limits tested in a practical program. However, in reality limits do exist. Following table shows some of these interesting limits.