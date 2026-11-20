
```c
break;
case 3:
    /* list all books of given author */
    disp_book_auth(0);
    break;
case 4:
    /* list the title of specified book */
    disp_book_auth(1);
    break;
case 5:
    /* list the count of books in the library */
    printf("\nTotal number of books = %d", count);
    break;
case 6:
    /* list the books in the order of accession number */
    sortbyano();
    break;
case 7:
    exit(0);
}
}
return 0;
}
/* Function to add a new book */
void add_book()
{
    if (count == 9)
    {
        printf("\nNo more space");
        return;
    }
    printf("\nEnter the details of the book");
    printf("\nName of the book: ");
    scanf("%s", book[count].book_title);
    printf("\nName of the author: ");
    scanf("%s", book[count].author_name);
    printf("\nAccession number of the book: ");
    scanf("%d", &book[count].accno);
    printf("\nPrice of the book: ");
    scanf("%f", &book[count].price);
    printf("\nIssued / Not Issued (0/1): ");
    scanf("%d", &book[count].flag);
    if ((book[count].flag != 0) && (book[count].flag != 1))
    {
        printf("\nImproper Status");
        return;
    }
    count++;
    printf("\nBook details entered");
}
/* Function to display books' info */
void disp_book()
{
    int i;
    printf("\nDetails of %d books in the library: ", count);
    for (i = 0; i < count; i++)
    {
        printf("\nName of the book: %s", book[i].book_title);
        printf("\nName of author: %s", book[i].author_name);
        printf("\nAccession number: %d", book[i].accno);
        printf("\nPrice of the book: %f", book[i].price);
        printf("\nStatus of the book: ");
        book[i].flag == 0 ? printf("Issued") : printf("Available");
        printf("\n\n");
    }
}
/* Function to display books' info for a given author */
void disp_book_auth(int aut_ano)
{
    char nm[20];
    int accno;
    int i = 0;
    int dec = 0;
    /* check if author name is given or accession no is given */
    if (aut_ano == 0)
    {
        printf("\nEnter the name of the author: ");
        scanf("%s", nm);
        printf("\nDetails of books by author %s in library. ", nm);
    }
    else
    {
        printf("\nEnter the accession number of the book: ");
        scanf("%d", &accno);
        printf("\nDetails of books with accession no %d: ", accno);
    }
    for (i = 0; i < count; i++)
    {
        if ((strcmp(nm, book[i].author_name) == 0) &&
            (aut_ano == 0))
            dec++;
        else
        {
            if (aut_ano == 1)
            {
                if (book[i].accno == accno)
                    dec++;
                else
                    continue;
            }
            else
                break;
        }
        printf("\nName of the book: %s", book[i].book_title);
        printf("\nName of author: %s", book[i].author_name);
        printf("\nAccession num of book: %d", book[i].accno);
        printf("\nPrice of the book: %f", book[i].price);
        printf("\nStatus of the book: ");
        book[i].flag == 0 ? printf("Issued") : printf("Available");
        printf("\n\n");
    }
    if (dec == 0)
        printf("\nNo such book");
}
/* Function to sort books by accession number */
void sortbyano()
{
    qsort((struct library *)book, count, sizeof(book[0]),
          sort_function);
    printf("\nAfter sorting by accession number ");
    disp_book();
}
int sort_function(const void *f, const void *ff)
{
    return (((struct library *)f)->accno -
            ((struct library *)ff)->accno);
}
void linkfloat()
{
    float a = 0, *b;
    b = &a;
    a = *b;
}
```

### (g) Define a function that compares two given dates. To store a date, use a structure that contains three members namely day, month and year. If the dates are equal the function should return 0, otherwise it should return 1.

## Program:

```c
/* Create Date structure and compare the dates */
#include <stdio.h>
#include <stdlib.h>
struct date
{
   int day, month, year ;
};
int check_date ( struct date *dt ) ;
int main( )
{
   int chkdt ;
   struct date d1, d2 ;
   /* Input the dates to be compared */
   printf ( "\nEnter the dates to be compared: " ) ;
   chkdt = check_date ( &d1 ) ;
   if ( chkdt == 0 )
      exit ( 0 ) ;
   fflush ( stdin ) ;
   chkdt = check_date ( &d2 ) ;
   if ( chkdt == 0 )
      exit ( 0 ) ;
   /*Compare the two structures*/
   if ( ( d1.day == d2.day ) && ( d1.month == d2.month )
      && ( d1.year == d2.year ) )
   {
      printf ( "\nDates are Equal" ) ;
   }
   else
   {
      printf ( "\nDates are Unequal" ) ;
   }
   return 0;
}
/* Function to check the date entered */
int check_date ( struct date *dt )
{
   printf ( "\nEnter date (dd: ) " );
   scanf ( "%d", &dt -> day ) ;
   printf ( "\nEnter month (mm): " );
   scanf ( "%d", &dt -> month ) ;
   printf ( "\nEnter year (yyyy): " );
   scanf ( "%d", &dt -> year ) ;
   if (( dt -> day > 31 || dt -> day < 0 ) ||
   ( dt -> month > 12 || dt -> month < 0 ) ||
   ( dt -> year > 9999 || dt -> year < 1000 ) )
   {
   printf ( "\nImproper date entered" );
   return ( 0 ) ;
   }
   else
   return ( 1 ) ;
}
```

## Console Input/Output

### [A] What will be the output of the following programs?

```c
(a) #include <stdio.h>
#include <ctype.h>
int main()
{
    char ch;
    ch = getchar();
    if (islower(ch))
        putchar(toupper(ch));
    else
        putchar(tolower(ch));
    return 0;
}
```

| Input | Output |
|-------|--------|
| a     | A      |
| Z     | z      |

```c
(b) #include <stdio.h>
int main()
{
    int i = 2;
    float f = 2.5367;
    char str[] = "Life is like that";
    printf("%4d\%1.3f\%14s\n", i, f, str);
    return 0;
}
```

Output:

```
2 2.537 Life is like that
```

```c
(c) #include <stdio.h>
int main()
{
   printf( "More often than \\b\\b not \\rthe person who \\
   wins is the one who thinks he can\\n" );
   return 0 ;
}
```

Output:

```
the person who                      wins is the one who thinks he can!
```

```c
(d) #include <conio.h>
char p[] = "The sixth sick sheikh's sixth ship is sick";
int main()
{
   int i = 0;
   while (p[i] != '\\0')
   {
      putchar(p[i]);
      i++;
   }
   return 0;
}
```

Output:

```
The sixth sick sheikh's sixth ship is sick
```

### [B] Point out the errors, if any, in the following programs:

```c
(a) #include <stdio.h>
int main()
{
   int i;
   char a[] = "Hello";
   while (a[i] != '\\0')
   {
      printf( "%c",*a );
      a++;
   }
   return 0;
}
```

Error. Lvalue required. Post-fix increment operator cannot be used with the name of the array.

```c
(b) #include <stdio.h>
int main()
{
   double dval;
   scanf("%f", &dval);
   printf("Double Value = %lf\n", dval);
   return 0;
}
```

No Error. But the format specifier used for double in scanf() should be lf instead of f.

```c
(c) #include <stdio.h>
int main()
{
   int ival;
   scanf("%d\n", &n);
   printf("Integer Value = %d\n", ival);
   return 0;
}
```

Error. Undefined symbol n.

```c
(d) #include <stdio.h>
int main()
{
   int dd, mm, yy;
   printf("Enter day, month and year\n");
   scanf("%d%d*c%d%*c%d", &dd, &mm, &yy);
   printf("The date is: %d- %d- %d\n", dd, mm, yy);
   return 0;
}
```

No Error. The asterisk (*) acts as a suppression character. Giving '*' in scanf() would skip the assignment of next scanned value to the specified address.

```c
(e) #include <stdio.h>
int main()
{
   char text;
   sprintf(text, "%4d\t%2.2f\n%s", 12, 3.452, "Merry Go Round");
   printf("%s\n", text);
   return 0;
}
```

Error. text must be char *.

```c
(f) #include <stdio.h>
int main()
{
   char buffer[50];
   int no = 97;
   double val = 2.34174;
   char name[10] = "Shweta";
   sprintf(buffer, "%%d %lf %%s", no, val, name);
   printf("%s\n", buffer);
   sscanf(buffer, "%%ad %2.2lf %s", &no, &val, name);
   printf("%s\n", buffer);
   printf("%%d %%lf %%s\n", no, val, name);
   return 0;
}
```

No error.

### [C] Answer the following:

(a) To receive the string "We have got the guts, you get the glory!" in an array char str[100] which of the following functions would you use.

- 1. scanf("%s", str);
- 2. gets(str);
- 3. getche(str);
- 4. fgetchar(str);

Answer:
2. gets()
