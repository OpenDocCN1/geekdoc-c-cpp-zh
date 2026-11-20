# Program:

```
/* To Read file in binary mode and display its contents */
# include <stdio.h>
int main( )
{
    struct donors
    {
        char name[ 21 ] ;
        char address[ 41 ] ;
        int age ;
        char bloodtype ;
    } ;
    struct donors hospital ;
    FILE *fp ;
    fp = fopen ( "hospital.dat", "rb" ) ;
    if ( fp == NULL )
    {
        puts ( "Cannot open file\n" ) ;
        exit ( 1 ) ;
    }
    while ( fread ( &hospital, sizeof ( hospital ), 1, fp ) == 1 )
    {
        if ( hospital.age < 25 && hospital.bloodtype == '2' )
            printf ( "%s %s %d %c\n", hospital.name,
                    hospital.address, hospital.age, hospital.bloodtype ) ;
    }
    fclose ( fp ) ;
    return 0 ;
}
```

In order to run this program, you must have a file "Hospital.dat". If you do not have such a file, you can use the following code to create this file with 5 records.

```
# include <stdio.h>
# include <stdlib.h>
int main( )
{
    struct donors
    {
```