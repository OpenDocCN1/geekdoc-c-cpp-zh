```
printf( "Part number Description
"Total value\n" );
printf( "======== ============ ========"
"===============" );
for( p = 1; p <= last_part_number(); p += 1 )
if ( read_part( p, &part ) )
printf( "%11lu %-*.*s $10hu %11.2f\n",
p, MAX_DESCRIPTION, MAX_DESCRIPTION,
part.description, part.quantity,
part.total_value );
}
/*
** Decode and process one transaction.
*/
int process_request( void )
{
char request[ MAX_REQUEST_LINE_LENGTH ];
char request_type[ 10 ];
char description[ DESCRIPTION_FIELD_LEN ];
Part_number part_number;
Quantity quantity;
Value price_each;
char left_over[ 2 ];
/*
** Prompt for and read the request. If end of file is reached, return
** FALSE to stop the main transaction loop.
*/
fputs( "\nNext request? ", stdout );
if ( fgets( request, MAX_REQUEST_LINE_LENGTH, stdin ) == NULL )
return FALSE;
/*
** See what type of request it is and decode the arguments. Note the
** attempt to extract one extra string (left_over) from each request to
** ensure that the user doesn't enter too much data.
*/
/*
** "end" and "total": take no arguments
*/
if ( sscanf( request, "%10s %1s", request_type, left_over ) == 1 &&
( strcmp( request_type, "end" ) == 0
|| strcmp( request_type, "total" ) == 0 ) {
if ( request_type[ 0 ] == 'e' )
/*
** 'end' request: return FALSE to stop the main
** transaction loop.
*/
```