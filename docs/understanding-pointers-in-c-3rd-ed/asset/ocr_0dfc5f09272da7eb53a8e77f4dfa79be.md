If we glance down a few lines in our program, we see the statement,

```
func_ptr = display ;
```

So we know that func_ptr is being assigned the address of display( ). Therefore, func_ptr must be a pointer to the function display( ).

Thus, all that the declaration

```
int ( *func_ptr )() ;
```

means is, that func_ptr is a pointer to a function, which returns an int. And to invoke the function we are just required to write the statement,

```
( *func_ptr )() ;
```

Pointers to functions are certainly awkward and off-putting. And why use them at all when we can invoke a function in a much simpler manner? What is the possible gain of using this esoteric feature of C? There are several possible uses:

+   (a) in writing memory resident programs
+   (b) in writing viruses, or vaccines to remove the viruses
+   (c) in developing COM / DCOM components
+   (d) in VC++ programming to connect events to function calls

All these topics form interesting and powerful applications and would call for separate chapters on each if full justice is to be given to them. Much as I would have liked to, for want of space I would have to exclude these topics.

# typedef with Function Pointers

We know that typedef is used to give convenient names to complicated datatypes. It is immensely useful when using pointers to functions. Given below are a few examples of its usage.

+   (1) typedef int ( *funcptr )();
+   funcptr fptr;
+   fptr is a pointer to a function returning an int.

+   (2) typedef int ( *fret_int )( char *, char * );
+   fret_int fri1, fri2 ;
+   fri1 and fri2 are pointers to function that accepts two char pointers and returns an int.

+   (3) typedef void ( *complex )() ;
+   complex c ;
+   c is a pointer to a function that doesn't accept any parameter and doesn't return anything.

+   (4) typedef char ( * ( *frpapfrc( ) )[] )() ;
+   frpapfrc f ;
+   f is a function returning a pointer to an array of pointers to functions returning a char.

+   (5) typedef int ( * ( * arr2d_ptr )( ) )[3][4] ;
+   arr2d_ptr p ;
+   p is a pointer to a function returning a pointer to a 2-D int array.

+   (6) typedef int ( * ( * ( * ptr2d_fptr )( ) )[10] )() ;
+   ptr2d_fptr p ;