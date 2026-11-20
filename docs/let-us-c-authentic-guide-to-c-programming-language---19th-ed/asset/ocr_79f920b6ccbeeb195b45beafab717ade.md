point with gets( ) is that it can receive a multi-word string. However, there is a pitfall in using gets( ). This is discussed in Chapter 18, along with a solution to overcome it.

# Pointers and Strings

Suppose we wish to store “Hello”. We may either store it in a string or we may ask the C compiler to store it at some location in memory and assign the address of the string to a char pointer. This is shown below.

```
char str1[] = "Hello", str2[20] = "Hi" ;
char *p = "Hello", *s = "Hi" ;
```

There is a subtle difference in usage of these two forms.

Here str1 acts as a constant pointer to a string, whereas, p acts as a pointer to a constant string. As a result, observe which operations are permitted on them, and which are not:

```
str1 = "Adieu" ;        /* error, constant pointer cannot change */
str1[2] = '2' ;         /* error, constant pointer cannot change */
str1++ ;                /* error, constant pointer cannot change */
*str1 = 'Z' ;           /* works, because string is not constant */
p = "Adieu" ;           /* works, because pointer is not constant */
p = s ;                 /* works, because pointer is not constant */
p++ ;                   /* works, because pointer is not constant */
*p = 'M' ;              /* error, because string is constant */
```

The keyword const can also be used in context of variables of type int, float, etc. as shown below:

```
const float pi = 3.14 ;
```

# Standard Library String Functions

With every C compiler, a large set of useful string handling library functions are provided. Figure 15.2 lists the more commonly used string functions along with their purpose.