```
char name ;
float price ;
int pages ;
} ;
struct book b1, b2, b3 ;
printf ( "Enter names, prices & no. of pages of 3 books\n" ) ;
scanf ( "% %f %d", &b1.name, &b1.price, &b1.pages ) ;
scanf ( "% %f %d", &b2.name, &b2.price, &b2.pages ) ;
scanf ( "% %f %d", &b3.name, &b3.price, &b3.pages ) ;
printf ( "And this is what you entered\n" ) ;
printf ( "% %f %d\n", b1.name, b1.price, b1.pages ) ;
printf ( "% %f %d\n", b2.name, b2.price, b2.pages ) ;
printf ( "% %f %d\n", b3.name, b3.price, b3.pages ) ;
return 0 ;
}
```

And here is the output...

```
Enter names, prices & no. of pages of 3 books
A 100.00 354
C 256.50 682
F 233.70 512
And this is what you entered
A 100.000000 354
C 256.500000 682
F 233.700000 512
```

This program demonstrates two fundamental aspects of structures:

+   (a) Declaration of a structure
+   (b) Accessing of structure elements

Let us now look at these concepts one-by-one.

# Declaring a Structure

In our example program, the following statement declares the structure type:

```
struct book
{
```