```
part.total_value -= quantity * unit_value;
part.quantity -= quantity;
fprintf( "Total profit: $%.2f\n",
quantity * ( price_each - unit_value ) );

write_part( part_number, &part );

}
}

/**
 * "delete"
 */
static void
delete( Part_number part_number )
{
    Part part;

    if( !read_part( part_number, &part ) )
        fprintf( stderr, "No such part\n" );
    else {
        part.description[ 0 ] = '\0';
        write_part( part_number, &part );
    }
}

/**
 * "print"
 */
static void
print( Part_number part_number )
{
    Part part;

    if( !read_part( part_number, &part ) )
        fprintf( stderr, "No such part\n" );
    else {
        printf( "Part number: %lu\n", part_number );
        printf( "Description: %s\n", part.description );
        printf( "Quantity on hand: %hu\n", part.quantity );
        printf( "Total value: $.2f\n", part.total_value );
    }
}

/**
 * "print all"
 */
static void
print_all( void )
{
    Part_number p;
    Part part;
```