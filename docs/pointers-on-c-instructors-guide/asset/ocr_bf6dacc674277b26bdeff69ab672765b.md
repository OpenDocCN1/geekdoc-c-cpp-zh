```
        else   return FALSE;
             total();
}
/**
 ** "new": requires description, quantity, cost each.  It uses the next
 ** available part number.
 */
else if ( sscanf( request, "new $20[^,],$lu,$lf %ls",
             description, &quantity, &price_each, left_over ) == 3 ) {
    new_part( description, quantity, price_each );
}
/**
 ** "buy" and "sell": require part-number, quantity, price each.
 */
else if ( sscanf( request, "$10s $lu,$hu,$lf %ls", request_type,
             &part_number, &quantity, &price_each, left_over ) == 4 &&
     ( strcmp( request_type, "buy" ) == 0
      || strcmp( request_type, "sell" ) == 0 ) {
    buy_sell( request_type[ 0 ], part_number, quantity,
            price_each );
}
/**
 ** "delete" and "print": require a part number.
 */
else if ( sscanf( request, "$10s $lu %ls", request_type, &part_number,
             left_over ) == 2 &&
     ( strcmp( request_type, "delete" ) == 0
      || strcmp( request_type, "print" ) == 0 ) {
    if ( request_type[ 0 ] == 'd' )
        delete( part_number );
    else
        print( part_number );
}
/**
 ** "print all": takes no arguments.
 */
else if ( sscanf( request, "print $10s %ls", request_type, left_over ) == 1
     && strcmp( request_type, "all" ) == 0 ) {
    print_all();
}
/**
 ** If nothing else worked, it must be an error.  Print an error message
 ** if the input line was not empty.
 */
else {
    if ( sscanf( request, "$10s", request_type ) == 1 )
```