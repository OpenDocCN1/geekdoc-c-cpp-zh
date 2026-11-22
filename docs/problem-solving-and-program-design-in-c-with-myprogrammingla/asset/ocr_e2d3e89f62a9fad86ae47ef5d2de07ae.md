# FIGURE 13.32 (continued)

```
/* Deletes nodes as requested */
printf("\nEnter a value to delete or # to quit> ", SENT);
for ( scanf( "%d", &next_key );
next_key != SENT;
scanf( "%d", &next_key ) )
if ( delete( &my_list, next_key ) ) {
printf( "\n%d deleted. New list: \n", next_key );
print_list( my_list );
} else {
printf( "\nNo deletion. #d not found \n", next_key );
}
}
return ( 0 );
}
```

Enter integer keys--end list with -999
5 8 4 6 -999
Ordered list before deletions:
size = 4
list = 4
5
6
8

Enter a value to delete or -999 to quit> 6
6 deleted. New list:
size = 3
list = 4
5
8

Enter a value to delete or -999 to quit> 4
4 deleted. New list:
size = 2
list = 5
8

Enter a value to delete or -999 to quit> -999