```
printf ( "Address of j = %u\n", &j ) ;
printf ( "Address of i = %u\n", "k" ) ;
printf ( "Address of k = %u\n", &k ) ;
printf ( "Value of j = %d\n", j ) ;
printf ( "Value of k = %d\n", k ) ;
printf ( "Value of i = %d\n", i ) ;
printf ( "Value of i = %d\n", * ( &i ) ) ;
printf ( "Value of i = %d\n", *j ) ;
printf ( "Value of i = %d\n", **k ) ;
return 0 ;
}
```

The output of the above program would be:

```
Address of i = 65524
Address of i = 65524
Address of i = 65524
Address of j = 65522
Address of j = 65522
Address of k = 65520
Value of j = 65524
Value of k = 65522
Value of i = 3
Value of i = 3
Value of i = 3
Value of i = 3
```

Figure 9.3 would help you in tracing out how the program prints the above output.

![](bbox=[0.243, 0.64, 0.755, 0.75])

Figure 9.3 Memory map of a variable and pointer variables.

Remember that when you run this program, the addresses that get printed might turn out to be something different than the ones shown in