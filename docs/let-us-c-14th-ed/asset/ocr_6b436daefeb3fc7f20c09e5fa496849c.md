```
/* FUNCTIONS.C */
extern int i ;
int fun1()
{
    i++ ;
    printf( "%d\n", i ) ;
    return 0 ;
}
int fun2()
{
    i-- ;
    printf( "%d\n", i ) ;
    return 0 ;
}
```

The output of the program would be

```
35
36
35
```

However, if we place the word **static** in front of an external variable (i in our case) it makes the variable private and not accessible to use in any other file.

(c) In the following statements the first three are definitions, whereas, the last one is a declaration.

```
auto int i ;
static int j ;
register int k ;
extern int l ;
```

# Which to Use When

Dennis Ritchie has made available to the C programmer a number of storage classes with varying features, believing that the programmer would be in a best position to decide which one of these storage classes should be used when. We can make a few ground rules for usage of