
The first `printf()` is as usual. The second `printf()` however is peculiar. We can't use `ptr.name` or `ptr.callno` because `ptr` is not a structure variable but a pointer to a structure, and the dot operator requires a structure variable on its left. In such cases C provides an operator `->`, called an arrow operator to refer to the structure elements. Remember that on the left hand side of the '.' structure operator, there must always be a structure variable, whereas on the left hand side of the '->' operator, there must always be a pointer to a structure. The arrangement of the structure variable and pointer to structure in memory is shown in the Figure 17.2.

![](img/ba4d03fb54edbb0717add6d6c33d7c02_370_0.png)

Can we not pass the address of a structure variable to a function? We can. The following program demonstrates this:

```c
/* Passing address of a structure variable */
#include <stdio.h>
struct book
{
    char name[ 25 ] ;
    char author[ 25 ] ;
    int callno ;
} ;
void display ( struct book * ) ;
int main( )
{
    struct book b1 = { "Let Us C", "YPK", 101 } ;
    display ( &b1 ) ;
    return 0 ;
}

void display ( struct book * b )
{
 printf ( "%s %s %d\n", b->name, b->author, b->callno );
}
```

And here is the output...

```
Let us C YPK 101
```

Again note that, to access the structure elements using pointer to a structure, we have to use the '->' operator.

Also, the structure **struct book** should be declared outside **main( )** such that this data type is available to **display( )** while declaring pointer to the structure.

(e) Consider the following code snippet:

```c
#include <stdio.h>
struct emp
{
 int a ;
 char ch ;
 float s ;
};
int main( )
{
 struct emp e ;
 printf ( "%u %u %u\n", &e.a, &e.ch, &e.s ) ;
 return 0 ;
}
```

If we execute this program using TC/TC++ Compiler we get the addresses as:

```
65518 65520 65521
```

As expected, in memory the **char** begins immediately after the **int** and **float** begins immediately after the **char**.

However, if we run the same program using Visual Studio compiler then the output turns out to be:

```
1245044 1245048 1245052
```

It can be observed from this output that the **float** doesn't get stored immediately after the **char**. In fact there is a hole of three bytes after the **char**. Let us understand the reason for this. Visual Studio is a 32-bit compiler targeted to generate code for a 32-bit microprocessor. The architecture of this microprocessor is such that it is able to fetch the data that is present at an address, which is a multiple of four much faster than the data present at any other address. Hence the Visual Studio compiler aligns every element of a structure at an address that is multiple of four. That's the reason why there were three holes created between the **char** and the **float**.

However, some programs need to exercise precise control over the memory areas where data is placed. For example, suppose we wish to read the contents of the boot sector (first sector on the hard disk) into a structure. For this the byte arrangement of the structure elements must match the arrangement of various fields in the boot sector of the disk. The **#pragma pack** directive offers a way to fulfill this requirement. This directive specifies packing alignment for structure members. The pragma takes effect at the first structure declaration after the pragma is seen.

Visual Studio compiler supports this feature, whereas Turbo C/C++ doesn't. The following code shows how to use this directive:

```c
#include <stdio.h>
#pragma pack(1)
struct emp
{
 int a ;
 char ch ;
 float s ;
} ;
#pragma pack()

int main( )
{
 struct emp e ;
 printf( "%u %u %u\n", &e.a, &e.ch, &e.s );
 return 0;
}
```

Here, #pragma pack ( 1 ) lets each structure element to begin on a 1-byte boundary as justified by the output of the program given below.

```
1245044 1245048 1245049
```

## Uses of Structures

Where are structures useful? The immediate application that comes to the mind is Database Management. That is, to maintain data about employees in an organization, books in a library, items in a store, financial accounting transactions in a company, etc. But mind you, use of structures stretches much beyond database management. They can be used for a variety of purposes like:

- (a) Changing the size of the cursor
- (b) Clearing the contents of the screen
- (c) Placing the cursor at an appropriate position on screen
- (d) Drawing any graphics shape on the screen
- (e) Receiving a key from the keyboard
- (f) Checking the memory size of the computer
- (g) Finding out the list of equipment attached to the computer
- (h) Formatting a floppy
- (i) Hiding a file from the directory
- (j) Displaying the directory of a disk
- (k) Sending the output to printer
- (l) Interacting with the mouse

And that is certainly a very impressive list! At least impressive enough to make you realize how important a data type a structure is and to be thorough with it if you intend to program any of the above applications.

## Summary

- (a) A structure is usually used when we wish to store dissimilar data together.
- (b) Structure elements can be accessed through a structure variable using a dot (.) operator.
- (c) Structure elements can be accessed through a pointer to a structure using the arrow (->) operator.
- (d) All elements of one structure variable can be assigned to another structure variable using the assignment (=) operator.
- (e) It is possible to pass a structure variable to a function either by value or by address.
- (f) It is possible to create an array of structures.

## Exercise

### [A] What will be the output of the following programs:

```c
#include <stdio.h>
#include <string.h>
int main()
{
    struct gospel
    {
        int num ;
        char mess1[ 50 ] ;
        char mess2[ 50 ] ;
    } m ;

    m.num = 1 ;
    strcpy ( m.mess1, "If all that you have is hammer" ) ;
    strcpy ( m.mess2, "Everything looks like a nail" ) ;

    /* assume that the structure is located at address 1004 */
    printf ( "%u %u \n", &m.num, m.mess1, m.mess2 ) ;
    return 0 ;
}
```

```c
#include <stdio.h>
#include <string.h>
int main()
{
    struct part
    {
        char partname[ 50 ] ;
        int partnumber ;
    } ;

    struct part p, *ptrp ;

    ptrp = &p ;
    strcpy ( p.partname , "CrankShaft" ) ;
    p.partnumber = 102133 ;

    printf ( "%s %d\n" , p.partname , p.partnumber ) ;
    printf ( "%s %d\n" , (*ptrp).partname , (*ptrp).partnumber ) ;
    printf ( "%s %d\n" , ptrp->partname , ptrp->partnumber ) ;

    return 0 ;
}
```

```c
#include <stdio.h>
struct gospel
{
   int num ;
   char mess1[ 50 ] ;
   char mess2[ 50 ] ;
} m1 = {
   2 , "If you are driven by success" ,
   "make sure that it is a quality drive"
} ;

int main( )
{
   struct gospel m2 , m3 ;
   m2 = m1 ;
   m3 = m2 ;
   printf ( "%d %s %s\n" , m1.num , m2.mess1 , m3.mess2 ) ;
   return 0 ;
}
```

### [B] Point out the errors, if any, in the following programs:

```c
(a) #include <stdio.h>
#include <string.h>
int main( )
{
   struct employee
   {
      char name[ 25 ] ;
      int age ;
      float salary ;
   } ;
}
struct employee e ;
strcpy ( e.name, "Shailesh" ) ;
age = 25 ;
salary = 15500.00 ;
printf ( "%s %d %f\n", e.name, age, salary ) ;
return 0 ;
}
```

```c
(b) #include <stdio.h>
int main()
{
struct
{
char bookname[ 25 ] ;
float price ;
};
struct book b = { "Go Embedded!", 240.00 } ;
printf ( "%s %f\n", b.bookname, b.price ) ;
return 0 ;
}
```

```c
(c) #include <stdio.h>
struct virus
{
char signature[ 25 ] ;
char status[ 20 ] ;
int size ;
} v[ 2 ] = {
"Yankee Doodle", "Deadly", 1813,
"Dark Avenger", "Killer", 1795
};
int main()
{
int i ;
for ( i = 0 ; i <= 1 ; i++ )
printf ( " %s %s\n", v.signature, v.status ) ;
return 0 ;
}
```

```c
(d) #include <stdio.h>
struct s
{
char ch;
int i;
float a;
};
void f ( struct s );
void g ( struct s * );

int main()
{
struct s var = { 'C', 100, 12.55 };
f ( var );
g ( &var );
return 0;
}
void f ( struct s v )
{
printf ( "%c %d %f\n", v -> ch, v -> i, v -> a ) ;
}
void g ( struct s * v )
{
printf ( "%c %d %f\n", v.ch, v.i, v.a ) ;
}
```

```c
(e) #include <stdio.h>
struct s
{
int i;
struct s * p;
};
int main()
{
struct s var1, var2 ;

var1.i = 100 ;
var2.i = 200 ;
var1.p = &var2 ;
var2.p = &var1 ;
printf ( "%d %d\n", var1.p -> i, var2.p -> i ) ;
return 0 ;
}
```
