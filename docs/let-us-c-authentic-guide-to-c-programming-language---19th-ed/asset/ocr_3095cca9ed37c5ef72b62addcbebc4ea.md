# A Word of Caution

Though usually a condition is used in **if** statement, any valid expression will also do. Thus, all the following **if** statements are valid.

```
if ( 3 + 2 % 5 )
    printf( "This works" ) ;
if ( a = 10 )
    printf( "Even this works" ) ;
if ( -5 )
    printf( "Surprisingly even this works" ) ;
```

Note that in C a non-zero value is considered to be true, whereas 0 is considered to be false. In the first **if**, the expression evaluates to 5 and since 5 is non-zero it is considered to be true. Hence the first **printf( )** gets executed.

In the second **if**, 10 gets assigned to **a** so the **if** is now reduced to **if ( a )** or **if ( 10 )**. Since 10 is non-zero, it is true hence again **printf( )** goes to work.

In the third **if**, -5 is a non-zero number, hence true. So again **printf( )** goes to work. In place of -5 even if a float like 3.14 were used, it would be considered to be true. So the issue is not whether the number is integer or float, or whether it is positive or negative. Issue is whether it is zero or non-zero.

A common mistake while using **if** statement is to write a semicolon (;) after the condition, as shown below.

```
scanf( "%d", &i );
if ( i == 5 )
    printf( "You entered 5\n" );
```

The ; makes the compiler to interpret the statement as if you have written it in following manner:

```
if ( i == 5 )
    ;
printf( "You entered 5\n" );
```

Here, if the condition evaluates to true, the ; ( null statement, which does nothing on execution) gets executed, following which **printf( )** gets executed. If the condition fails, then straightaway **printf( )** gets