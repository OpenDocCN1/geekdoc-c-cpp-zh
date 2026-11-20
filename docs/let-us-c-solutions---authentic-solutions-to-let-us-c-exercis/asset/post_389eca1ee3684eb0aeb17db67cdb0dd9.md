
## (2)

Write a program to retrieve information on parts with serial numbers between BB1 and CC6.

### Program:

```c
/* Create structure to store engine parts data */
#include <stdio.h>
struct automobile
{
    int s_no ;
    int year_o_manu ;
    char material[ 20 ] ;
    int quantity ;
};
struct automobile part[ 2 ] ;
void retrieve( );
void display( );
void set_auto_data( );
int main( )
{
    int i ;
    /* set the values for the records*/
    set_auto_data( );
    /* list all the records*/
    display( );
    /* retrieve info on parts from BB1 to CC6*/
    retrieve( );
    return 0;
}
void retrieve( )
{
    int i, j = 0 ;
    printf( "\nList of parts between BB1 & CC6:" ) ;
    for ( i = 0 ; i < 2 ; i++ )
    {
        if ( ( part[ i ].s_no >= 0xbb1 ) && ( part[ i ].s_no <= 0xcc6 ) )
        {
            j = 1 ;
            printf( "\n\n\tPart Number = %d", i ) ;
            printf( "\nSerial Number = %x", part[ i ].s_no ) ;
            printf( "\nYear of manufacturing = %d", part[i].year_o_manu );
            printf( "\nMaterial used = %s", part[i].material );
            printf( "\nMfg Quantity = %d", part[i].quantity );
        }
    }
    if ( j == 0 )
        printf( "\nNo such record present" );
}

void display( )
{
    int i;
    for ( i = 0 ; i < 2 ; i++ )
    {
        printf( "\n\n\tPart Number = %d", i );
        printf( "\nSerial Number = %s", part[i].s_no );
        printf( "\nYear of mfg = %d", part[i].year_o_manu );
        printf( "\nMaterial used : %s", part[i].material );
        printf( "\nManufacture Quantity = %d", part[i].quantity );
    }
}

void set_auto_data( )
{
    int i;
    for ( i = 0 ; i < 2 ; i++ )
    {
        while ( 1 )
        {
            printf( "\nEnter the serial Number of the part" );
            printf( "\nNumber must be between AA0 and FF9 " );
            scanf( "%s", &part[i].s_no ) ;
            if ( part[i].s_no > 0xAA0 && part[i].s_no <= 0xFF9 )
                break ;
        }
        printf( "\nEnter the Year of manufacturing of the part" );
        scanf( "%d", &part[i].year_o_manu ) ;
        printf( "\nEnter the material of the part" );
        scanf( "%s", &part[i].material ) ;
        fflush( stdin ) ;
        printf( "\nEnter the quantity of the part" );
        scanf( "%d", &part[i].quantity ) ;
    }
}
```

## (d)

A record that contains name of cricketer, his age, number of test matches he has played and the average runs that he has scored. Create an array of structures to hold records of 20 such cricketers and then write a program to read these records and arrange them in ascending order by average runs. Use the qsort( ) standard library function.

### Program:

```c
/* Create array of structures, sort and display */
#include <malloc.h>
#include <stdio.h>
#include <stdlib.h>
void fun( );
int sort_fun( const void *, const void * );
void sortbyavg( );
void display( ) ;
void setdata( );
/* Function to link the floating point formats */
void fun( )
{
    float f, *ff = &f;
}
struct cric_player
{
    char name[ 20 ] ;
    int age ;
    int notest ;
    float avgrun ;
};
struct cric_player cpl[ 3 ] ;
int main( )
{
    /* set the values of the structure elements */
    setdata( ) ;
    /* display all the entries present in the structure */
    printf( "\nData as entered : \n" ) ;
    display( ) ;
    /* sort the array of structures */
    sortbyavg( ) ;
    printf( "\nData sorted on Average Runs :\n" ) ;
    display( ) ;
    return 0 ;
}
/* Function used for sorting the array of structures */
void sortbyavg( )
{
    int i, j ;
    struct cric_player t ;
    qsort ( ( struct cric_player * ) cpl, 3, sizeof ( cpl[ 0 ] ), sort_fun ) ;
}

int sort_fun ( const void *f, const void *ff )
{
    return ( ( ( struct cric_player * ) f ) -> avgrun -
             ( ( struct cric_player * ) ff ) -> avgrun ) ;
}

/* Function to display all the entries present in the structure */
void display( )
{
    int i ;
    for ( i = 0 ; i < 3 ; i++ )
    {
        printf ( "\n\n\tName : %s", cpl[ i ].name ) ;
        printf ( "\n\tAge : %d", cpl[ i ].age ) ;
        printf ( "\n\tNo of tests : %d", cpl[ i ].notest ) ;
        printf ( "\n\tAverage : %f", cpl[ i ].avgrun ) ;
    }
}

/* Function to set the values of the structure */
void setdata( )
{
    int i ;
    for ( i = 0 ; i < 3 ; i++ )
    {
        printf ( "\nEnter the name : " ) ;
        scanf ( "%s", &cpl[ i ].name ) ;
        fflush ( stdin ) ;
        printf ( "\nEnter the age : " ) ;
        scanf ( "%d", &cpl[ i ].age ) ;
        fflush ( stdin ) ;
        printf ( "\nEnter the total number of test matches played." ) ;
        scanf ( "%d", &cpl[ i ].notest ) ;
        fflush ( stdin ) ;
        printf ( "\nEnter the average number of runs:\n\t" ) ;
        scanf ( "%f", &cpl[ i ].avgrun ) ;
        fflush ( stdin ) ;
    }
}
```

## (e)

Suppose there is a structure called **employee** that holds information like employee code, name and date of joining. Write a program to create an array of structures and enter some data into it. Then ask the user to enter current date. Display the names of those employees whose tenure is greater than equal to 3 years.

### Program:

```c
/* To display the names of those employees whose tenure is
greater than equal to 3 years */
#include <stdio.h>
#include <stdlib.h>
#define NOOFEMP 5
struct date
{
    int day, month, year ;
} ;
int check_date ( struct date *dt ) ;
int main( )
{
    struct employee
    {
        int code ;
        char emp_name [ 20 ] ;
        struct date doj ;
    } ;
    struct employee emp [ NOOFEMP ] ;
    int i, chkdt ;
    struct date curr ;
    printf ( "\nEnter current date. " ) ;
    chkdt = check_date ( &curr ) ;
    if ( chkdt == 0 )
    {
        printf ( "\nImproper date entered" );
        exit ( 0 );
    }
    printf ( "\nEnter the info for %d employees : ", NOOFEMP );
    for ( i = 0 ; i < NOOFEMP ; i++ )
    {
        fflush ( stdin ) ;
        printf ( "\nEmp no %d : \nCode : ", i ) ;
        scanf ( "%d", &emp[ i ].code ) ;
        printf ( "\nName : " ) ;
        scanf ( "%s", emp[ i ].emp_name ) ;
        printf ( "\nDate of Joining (dd-mm-yyyy) : " ) ;
        chkdt = check_date ( &emp[ i ].doj ) ;
        if ( chkdt == 0 )
        {
            printf ( "\nImproper date entered" );
            exit ( 0 );
        }
    }
/* Print names of employees whose tenure is 3 years or more */
printf ( "\nEmployees whose tenure is 3 years or more : " );
for ( i = 0 ; i < NOOFEMP ; i++ )
{
    if ( curr.year > emp[ i ].doj.year + 3 )
    {
        printf ( "\n%s", emp[ i ].emp_name ) ;
        break ;
    }
    else
    {
        if ( curr.year == emp[ i ].doj.year + 3 )
        {
            if ( curr.month > emp[ i ].doj.month )
            {
                printf ( "\n%s", emp[ i ].emp_name ) ;
            }
            else
            {
                if ( ( curr.month == emp[ i ].doj.month ) &&
                ( curr.day >= emp[ i ].doj.day ) )
                printf ( "\n%s", emp[ i ].emp_name ) ;
            }
        }
    }
}
    }
    }
}
return 0 ;
}
/* Function to check the date entered */
int check_date( struct date *dt )
{
    printf( "\nEnter date (dd): " ) ;
    scanf ( "%d", &dt -> day ) ;
    printf ( "\nEnter month (mm): " ) ;
    scanf ( "%d", &dt -> month ) ;
    printf ( "\nEnter year (yyyy): " ) ;
    scanf ( "%d", &dt -> year ) ;
    if ( ( dt -> day > 31 || dt -> day < 0 ) ||
         ( dt -> month > 12 || dt -> month < 0 ) ||
         ( dt -> year > 9999 || dt -> year < 1000 ) )
    {
        return ( 0 ) ;
    }
    else
        return ( 1 ) ;
}
```

## (f)

Create a structure called library to hold accession number, title of the book, author name, price of the book, and flag indicating whether book is issued or not. Write a menu-driven program that implements the working of library. The menu options should be:

- (1) Add book information
- (2) Display book information
- (3) List all books of given author
- (4) List the title specified by accession number
- (5) List the count of books in the library
- (6) List the books in the order of accession number
- (7) Exit

### Program:

```c
/* A menu driven program */
#include <stdio.h>
#include <string.h>
#include <stdio.h>
void add_book( );
void disp_book( );
void disp_book_auth ( int aut_ano );
void sortbyano( );
int sort_function ( const void *f, const void *ff );
void linkfloat( );
struct library
{
    char book_title [ 20 ] ;
    char author_name [ 20 ] ;
    int accno ;
    float price ;
    int flag ;
} ;
int count ;
struct library book [ 10 ] ;
int main( )
{
    int choice ;
    while ( 1 )
    {
        printf( "\n1. Add book information" ) ;
        printf( "\n2. Display book information" ) ;
        printf( "\n3. List all books of given author" ) ;
        printf( "\n4. List the title of specified book" ) ;
        printf( "\n5. List the count of books in the library" ) ;
        printf( "\n6. List the books in order of accession number" ) ;
        printf( "\n7. Exit" ) ;
        printf( "\nYour choice ?" ) ;
        scanf( "%d", &choice ) ;
        switch ( choice )
        {
            case 1 :
                /* add book information */
                add_book( ) ;
                break ;
            case 2 :
                /* display book information */
                disp_book( ) ;
```
