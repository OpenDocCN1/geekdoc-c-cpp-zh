
```
/* Program 8 */
main()
{
    int a = 10 ;
    int b = 20 ;

    swapr( &a, &b ) ;
    printf( "\na = %d", a ) ;
    printf( "\nb = %d", b ) ;
}
```

```
swapr( int *x, int *y )
{
    int t ;

    t = *x ;
    *x = *y ;
    *y = t ;
}
```

The output of the above program would be:

a = 20
b = 10

Using ‘call by reference’ intelligently we can make a function return more than one value at a time, which is not possible ordinarily. This is shown in the program given below.

```
/* Program 9 */
main()
{
    int radius ;
    float area, perimeter ;

    printf( "\nEnter radius of a circle " ) ;
    scanf( "%d", &radius ) ;
    areaperi ( radius, &area, &perimeter ) ;
    printf( "Area = %f", area ) ;
    printf( "\nPerimeter = %f", perimeter ) ;
}

areaperi ( int r, float *a, float *p )
{
    *a = 3.14 * r * r ;
    *p = 2 * 3.14 * r ;
}
```

And here is the output...

Enter radius of a circle 5
Area = 78.500000
Perimeter = 31.400000

Here, we are making a mixed call, in the sense, we are passing the value of radius but, addresses of area and perimeter. And since we are passing the addresses, any change that we make in values stored at addresses contained in the variables a and p, would make the change effective even in main(). That is why when the control returns from the function areaperi( ) we are able to output the values of area and perimeter.

Thus, we have been able to return two values from a called function. This helps us to overcome the limitation of the return statement, which can return only one value from a function at a time.

## Functions Returning Pointers

The way functions return an int, a float, a double or any other data type, it can even return a pointer. However, to make a function return a pointer it has to be explicitly mentioned in the calling function as well as in the function definition. The following program illustrates this.

```
/* Program 10 */
main()
{
    int *p ;
    int *fun() ; /* prototype declaration */
    p = fun() ;
    printf ( "\n%u", p ) ;
    printf ( "\n%d", *p ) ;
}
int *fun() /* function definition */
{
    int i = 20 ;
    return ( &i ) ;
}
```

This program shows how a pointer can be returned from a function. Note that the prototype declaration tells the compiler that fun( ) is a function which receives nothing but returns an integer pointer. The first printf( ) would output the address contained in p (address of i). Can you guess what the second printf( ) would output? No, it won't print 20. This is because, when the control comes back from fun( ), i dies. So even if we have its address in p we can't access i since it is already dead. If you want i to survive and *p to give 20 then make sure that you declare i as static as shown below:

```
static int i = 20 ;
```

## Solved Problems

### [A] What will be the output of the following programs:

```
(1) main()
{
    int i = -5, j = -2 ;
    junk ( i, &j ) ;
    printf ( "\ni = %d j = %d", i, j ) ;
}
junk ( int i, int *j )
{
    i = i * i ;
    *j = *j * *j ;
}
```

### Output

i = -5 j = 4

### Explanation

One doubt immediately comes to the mind—can we use same variable names in different functions? Yes, by all means, without absolutely any conflict. Thus, the two sets of i and j are two totally different sets of variables. While calling the function junk( ) the value of i and the address of j are passed to it. Naturally, in junk( ) i is declared as an ordinary int, whereas, j is declared as a pointer to an int.

Even though the value of i is changed to 25 in junk( ), this change will not be reflected back in main( ). As against this, since j's address is being passed to junk( ), any change in junk( ) gets reflected back in main( ). Hence *j * *j, which evaluates to 4 is reflected back in main( ).

```
(2) #include "stdio.h"
main()
{
 int a, b = 5 ;
 a = b + NULL ;
 printf ( "%d", a ) ;
 }
```

### Output

5

### Explanation

NULL has been defined in "stdio.h" as follows:

```
#define NULL 0
```

Hence, during preprocessing NULL will be replaced by 0, resulting into 5 getting stored in a.

```
(3) #include "stdio.h"
main()
{
 printf ( "%d %d", sizeof ( NULL ), sizeof ( "" ) ) ;
 }
```

### Output

2 1

### Explanation

While finding out size of NULL, we are truly speaking finding out size of 0. This is an integer, hence its size is reported as 2 bytes.

Even though the string "" is empty it still contains the character, '\0'. Hence its size turns out to be 1 byte.

```
(4) main()
{
 float a = 7.999999 ;
 float *b, *c ;
 b = &a ;
 c = b ;
 printf ( "\n%u %u %u", &a, b, c ) ;
 printf ( "\n%d %d %d %d", a, *( &a ), *b, *c ) ;
 }
```

### Output

4200 4200 4200
0 24576 -3 16415

### Explanation

b contains the address of variable a. Since a is a float, b must be a float pointer. The same address is then assigned to c. Therefore c has also been declared as a float pointer. The first printf( ) prints the address of a in three different ways. No problem there. What is surprising is the output of the second printf( ). Through this printf( ) we are attempting to print 7.999999 by applying pointer operators on a, b and c. a, *(&a), *b, *c all yield 7.999999 but when they are printed using %d, printf( ) blows it up as the output above would justify.

So always remember to use %f to print floating point values. Don't rely on printf() to truncate a float value to an integer during printing by using a %d. Vice versa also it is true. The following statements would not print 7.000000. Don't be surprised if you get some odd value. In that sense %d and %f are a little unreliable.

```
int i = 7;
printf ("%f", i);
```

```
(5)
main()
{
int *c;
c = check ( 10, 20 );
printf ( "\nc = %u", c );
}

check ( int i, int j )
{
int *p, *q;
p = &i;
q = &j;
if ( i >= 45 )
return ( p );
else
return ( q );
}
```

### Output

Error message: Non portable pointer assignment in main

### Explanation

The reason for the error is simple. The integers being passed to check( ) are collected in i and j, and then their addresses are assigned to p and q. Then in the next statement conditional operators test the value of i against 45, and return either the address stored in p or the address stored in q. It appears that this address would be collected in c in main( ), and then would be printed out. And there lies the error. The function check( ) is not capable of returning an integer pointer. All that it can return is an ordinary integer. Thus just declaring c as an integer pointer is not sufficient. We must make the following modifications in the program to make it work properly.

```
main()
{
int *c;
int *check ( int, int );
c = check ( 10, 20 );
printf ( "\nc = %u", c );
}

int *check ( int i, int j )
{
......
......
}
```

```
(6)
main()
{
float *jamboree ( float * );
float p = 23.5, *q;
q = &p;
printf ( "\nq before call = %u", q );
q = jamboree ( &p );
printf ( "\nq after call = %u", q );
}

float *jamboree ( float *r)
{
r = r + 1;
return (r) ;
}
```

### Output

q before call = 5498
q after call = 5502

### Explanation

In main(), q has been declared as a float pointer. It means q is a variable capable of holding the address of a float. Through q = &p the address of p, a float, is stored in q and then printed out through the printf(). This is the value of q before jamboree() is called. When jamboree() is called the address of p is sent to it and is collected in r. At this juncture r contains 5498 (when we ran the program it was 5498; when you execute the program this may turn out to be some other address). When r is incremented it would become 5502. Why a step of 4? Because r is a float pointer and on incrementing it by 1 it would point to the next float which would be present 4 bytes hence, since every float is 4 bytes long. The return statement then returns this address 5502 back to main().

Since a float pointer is being returned, a declaration float *jamboree ( float * ) is necessary in main(), which tells the compiler that down the line there exists a function called jamboree(), which will receive a float pointer and will return a float pointer.

### [B] Answer the following:

- (1) Can you write another expression which does the same job as ++*ptr?

### Explanation

```
(*ptr)++
```

- (2) In the following program add a statement in the function fun() such that address of a gets stored in j.

```
main()
{
    int *j ;
    void fun ( int ** ) ;

    fun ( &j ) ;
}
void fun ( int **k )
{
    int a = 10 ;
    /* add statement here */
}
```

### Explanation

```
*k = &a ;
```

- (3) Are the expressions *ptr++ and ++*ptr same?

### Explanation

No. *ptr++ increments the pointer and not the value pointed by it, whereas, ++*ptr increments the value being pointed to by ptr.

- (4) Where can pointers be used?

### Explanation
