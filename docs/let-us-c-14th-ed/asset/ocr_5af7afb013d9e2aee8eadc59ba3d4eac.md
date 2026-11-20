```
}
```

And the output would look like...

```
I am in main
I am in italy
I am in brazil
I am in argentina
I am back in italy
I am finally back in main
```

Here, main() calls other functions, which in turn call still other functions. Trace carefully the way control passes from one function to another. Since the compiler always begins the program execution with main(), every function in a program must be called directly or indirectly by main(). In other words, the main() function drives other functions.

Let us now summarize what we have learnt so far.

+   (a) A function gets called when the function name is followed by a semicolon ( ; ). For example,

```
argentina();
```

+   (b) A function is defined when function name is followed by a pair of braces ( { } ) in which one or more statements may be present. For example,

```
void argentina()
{
    statement 1 ;
    statement 2 ;
    statement 3 ;
}
```

+   (c) Any function can be called from any other function. Even main() can be called from other functions. For example,

```
# include <stdio.h>
void message( ) ;
int main()
{
```