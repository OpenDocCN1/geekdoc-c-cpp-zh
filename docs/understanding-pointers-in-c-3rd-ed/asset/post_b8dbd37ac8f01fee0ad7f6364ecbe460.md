
```
{
 if (*s)
 printf( "%c", *s ) ;
 s++ ;
 }
}
```

## Output

No output

## Explanation

Though you may not have expected zeroes to be outputted this time, you surely did expect some output! We stored the character corresponding to ASCII 0 in all 10 elements of the string. Next, we assign s, a char pointer, the base address of the string. Through the for loop, we are attempting to print out all elements one by one, but not before imposing the if condition.

The if is made to test the value at address contained in s before the execution of printf(). First time through the loop, *s yields ASCII 0. Therefore the if statement reduces to if ( 0 ), and as 0 stands for falsity, the condition fails. Hence, s is incremented and control loops back to for without executing the printf(). The same thing happens the next time around, and the next, and so on, till the for loop ends, resulting in no output at all.

```
(7) main()
{
 printf( "%c", "abcdefgh"[4] );
}
```

## Output

e

## Explanation

We know that expression a[4] gets converted to *( a + 4 ), where a gives the base address of the array. On similar lines "abcdefgh"[4] becomes *( "abcdefgh" + 4 ). This is same as *( base address + 4 ). ( base address + 4 ) yields address of 'e'. Thus, what gets passed to printf() is the character 'e', which is promptly printed out.

```
(8) main()
{
 char str[7] = "Strings" ;
 printf( "%s", str ) ;
}
```

## Output

Cannot predict.

## Explanation

Here str[] has been declared as a 7 character array and into it a 8 character string has been stored. This would result into overrunning of the byte beyond the seventh byte reserved for the array with a '\0'. There is always a possibility that something important gets overwritten, which would be unsafe.

```
(9) main()
{
 char *str[] = { "Frogs", "Do", "Not", "Die", "They", "Croak" } ;
 printf( "%d %d", sizeof( str ), sizeof( str[0] ) ) ;
}
```

## Output

12 2

## Explanation

Mentioning the name of the array gives its base address. However, when used with sizeof() it yields the number of bytes occupied by the array in memory. Since str is holding six addresses, of 2 bytes each, sizeof( str ) yields 12.

str[0] yields address of "Frogs". This address is reported as 2 bytes big.

```
(10) main()
{
    char s[] = "C smart" ;
    int i ;
    for( i = 0 ; s[i] ; i++ )
        printf( "\n%c %c %c %c", s[i], i[s], *( s + i ), *( i + s ) ) ;
}
```

## Output

```
C C C C
s s s s
m m m m
a a a a
r r r r
t t t t
! ! ! !
```

## Explanation

The above program rubs in the point that s[i], i[s], *( s + i ) and *( i + s ) are various ways of referring to the same element, that is the ith element of the string s. Each element of the string is printed out four times, till the end of the string is encountered. Note that in the for loop there is an expression s[i] in the condition part. This means the loop would continue to get executed till s[i] is not equal to zero. We can afford to say this because a string always ends with a '\0', whose ASCII value is 0. Thus the for loop will be terminated when the expression s[i] yields a '\0'.

```
(11) main()
{
    char s[] = "Oinks Grunts and Guffaws" ;
    printf( "\n%c", &(s[2]) ) ;
    printf( "\n%s", s + 5 ) ;
    printf( "\n%s", s ) ;
    printf( "\n%c", *( s + 2 ) ) ;
    printf( "\n%u", s ) ;
}
```

## Output

```
n
Grunts and Guffaws
Oinks Grunts and Guffaws
n
404
```

## Explanation

In the first printf() the 'address of' operator, &, gives the address of the second element of the string. Value at this address is 'n', which is printed out by the printf() using %c.

Since s gives the base address of the array, ( s + 5 ) would give the address of the fifth element from the base address.

This address is passed to the second printf(). Using the format specification %s, the contents of the string are printed out the 5th element onwards.

The third printf() prints the entire string, as the base address of the string is being passed to it.

The fourth printf() is made to print the second character of the string, as *( s + 2 ) is nothing but s[2]. Thus 'n' gets printed.

Does the output of the final printf() surprise you by printing out a number, 404? Note that the format specification %u is used with s, which gives the base address of the string. It happened to be 404 when we executed the program, which got printed out. On executing the same yourself, you may get any other address, depending on what address is allotted to the string by the compiler.

```
(12) main()
{
    char arr[] = "Pickpocketing my peace of mind.";
    int i ;
    printf ( "%c", arr ) ;
    arr++ ;
    printf ( "%c", arr ) ;
}
```

## Output

Error message: Lvalue required in function main

## Explanation

Though everything seems to be in order at first glance, there lies a fundamental error in our program. When we say arr, we are referring to the base address of the string. This is the only information that helps the C compiler keep track of the string arr[ ]. If this information is lost, there is no way the compiler can access the string. So, this particular address is given a favoured status, that of a constant. The statement arr++ is essentially wrong because a constant can't be incremented and hence the compiler asks for an Lvalue, which is a value that can be changed.

```
(13) main()
{
    char str[] = "Limericks" ;
    char *s ;
    s = &str[6] - 6 ;
    while ( *s )
        printf ( "%c", *s++ ) ;
}
```

## Output

Limericks

## Explanation

The following figure would help in analyzing this program.

![](img/6577173eed0a4e69b21775a979fdd704_85_0.png)

## Figure 3.4

s has been declared as a pointer to a char, whereas str[] has been declared as a character string. Let us now evaluate the expression as &str[6] - 6. Here &str[6] gives the address of the sixth element of the string. This address can also be obtained by the expression str + 6. On subtracting 6 from this, we end up with good old str, the address of the zeroth element, which is assigned to s.

In the printf(), the value at address contained in s is printed, and then s gets incremented so that it points to the next character in the string. The while loop continues till s doesn't point to '\0', which marks the end of the string. When s points to '\0', the value of *s would be 0, a falsity. Hence the while loop will be terminated.

```
(14) main()
{
    static char *s[] = {
        "ice",
        "green",
        "cone",
        "please"
    };
    static char **ptr[] = { s + 3, s + 2, s + 1, s };
    char **p;
    p = ptr;
    printf( "%s", ++*ptr );
    printf( "%s", *--*++ptr + 3 );
    printf( "%s", *ptr[-2] + 3 );
    printf( "%s", ptr[-1][-1] + 1 );
}
```

## Output

```
cone

ase
reen
```

## Explanation

This time we seem to be faced with a galaxy of stars! We would do well to take the help of a figure in crossing them one by one. At the outset, s [] has been declared and initialised as an array of pointers. Simply saying s gives us the base address of this array, 4006 as can be seen from Figure 3.5. ptr[] stores the addresses of the locations where the base addresses of strings comprising s [] have been stored, starting with the last string. To put it more clearly, ptr[0] stores the address 4012, which is the address at which base address of the string "please" is stored. Similarly, ptr[1] stores the address 4010, which is where the base address of the string "cone" is stored, and so on. Since ptr[] essentially stores addresses of addresses, each element of it is a pointer to a pointer, and has been declared as such using **.

Finally, the base address of ptr[] is assigned to a pointer to a pointer to a pointer, p. Reeling?! Going through the figure

![](img/6577173eed0a4e69b21775a979fdd704_86_0.png)

## Figure 3.5

would decidedly aid you to get disentangled. Thus, p is assigned the address 6020.

Having sorted out what is present where, we now proceed to the printf(). Let us tackle the expressions one by one.

```
**+p
```

The first one prints out the string starting from the address ***+p. The ++ goes to work first and increments p not to 6021, but to 6022. The C compiler has been made to understand that on incrementing a pointer variable, it is to

point to the next location of its type. The words 'of its type' hold significance here. A pointer to a char on incrementing goes one byte further, since a char is a 1-byte entity. A pointer to an int points 2 bytes further, as an int is a 2-byte entity. Also, a pointer by itself is always a 2-byte entity, so incrementing a pointer to a pointer would advance you by 2 bytes.

Having convinced ourselves that p now stores 6022, we go on to evaluate the expression further. *p signifies contents of 6022, i.e. 4010. **p means value at this address, i.e. value at 4010, which is address 1010. The printf() prints the string at this address, which is "cone".

```
*-*+p + 3
```

p, presently contains 6022, which on incrementing becomes 6024. Value at this address is the address 4008, or in terms of s, s + 1. On this the decrement operator -- works to give 4006, i.e. s. Value at 4006, or (*s) is 1000. Thus the expression is now reduced to ( 1000 + 3 ), and what finally gets passed to printf() is the address 1003. Value at this address is a '\0', as at the end of every string a '\0' is inserted automatically. This '\0' is printed out as a blank by printf().

```
*p[2] + 3
```

The current address in p is 6024. *p[2] can be thought of as *( ( p - 2 ) ), as num[i] is same as *( num + i ). This in turn evaluates as *( *( 6024 - 2 ) ), i.e. *( * ( 6022 ) ), as p is a pointer to a pointer. This is equal to *( 4012 ), as at 6020 the address 4012 is present. Value at 4012 is 1015, i.e. the base address of the fourth string, "please". Having reached the address of letter 'p', 3 is added, which yields the address 1018. The string starting from 1018 is printed out, which comprises of the last three letters of "please", i.e. 'ase'.
