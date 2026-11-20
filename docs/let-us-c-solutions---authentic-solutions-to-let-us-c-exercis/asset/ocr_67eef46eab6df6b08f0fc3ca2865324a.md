```
# include <string.h>
# include <stdio.h>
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