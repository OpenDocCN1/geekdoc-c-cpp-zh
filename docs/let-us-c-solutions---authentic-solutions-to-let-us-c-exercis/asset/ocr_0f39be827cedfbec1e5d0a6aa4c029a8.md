```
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

(f) Create a structure called library to hold accession number, title of the book, author name, price of the book, and flag indicating whether book is issued or not. Write a menu-driven program that implements the working of library. The menu options should be:

+   (1) Add book information
+   (2) Display book information
+   (3) List all books of given author
+   (4) List the title specified by accession number
+   (5) List the count of books in the library
+   (6) List the books in the order of accession number
+   (7) Exit

Program:

```
/* A menu driven program */
# include <stdio.h>
```