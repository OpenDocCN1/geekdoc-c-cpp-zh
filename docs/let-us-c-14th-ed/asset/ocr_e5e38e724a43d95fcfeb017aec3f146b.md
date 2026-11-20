```
gotoxy ( 30, 16 ) ;
printf ( "4. Delete Records" ) ;
gotoxy ( 30, 18 ) ;
printf ( "0. Exit" ) ;
gotoxy ( 30, 20 ) ;
printf ( "Your choice" ) ;

fflush ( stdin ) ;
choice = getche() ;
switch ( choice )
{
case '1' :

fseek ( fp, 0, SEEK_END ) ;
another = 'Y' ;

while ( another == 'Y' )
{
printf ( "\nEnter name, age and basic salary " ) ;
scanf ( "%s %d %f", e.name, &e.age, &e.bs ) ;
fwrite ( &e, recsize, 1, fp ) ;
printf ( "\nAdd another Record (Y/N) " ) ;
fflush ( stdin ) ;
another = getche() ;
}

break ;

case '2' :
rewind ( fp ) ;

while ( fread ( &e, recsize, 1, fp ) == 1 )
printf ( "\n%s %d %f", e.name, e.age, e.bs ) ;

break ;

case '3' :

another = 'Y' ;
while ( another == 'Y' )
```