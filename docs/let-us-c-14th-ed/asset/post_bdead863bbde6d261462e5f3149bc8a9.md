
And here's the output...

```
Smile, and the world smiles with you...
Cry, and you stop the monotony!
```

Here, we have defined two functions—main() and message(). In fact, we have used the word message at three places in the program. Let us understand the meaning of each.

The first is the function prototype declaration and is written as:

```
void message() ;
```

This prototype declaration indicates that message() is a function which after completing its execution does not return any value. This 'does not return any value' is indicated using the keyword void. It is necessary to mention the prototype of every function that we intend to define in the program.

The second usage of message is...

```
void message()
{
 printf ( "Smile, and the world smiles with you...\n" ) ;
}
```

This is the function definition. In this definition right now we are having only printf(), but we can also use if, for, while, switch, etc., within this function definition.

The third usage is...

```
message() ;
```

Here the function message() is being called by main(). What do we mean when we say that main() 'calls' the function message() ? We mean that the control passes to the function message(). The activity of main() is temporarily suspended; it falls asleep while the message() function wakes up and goes to work. When the message() function runs out of statements to execute, the control returns to main(), which comes to life again and begins executing its code at the exact point where it left off. Thus, main() becomes the 'calling' function, whereas message() becomes the 'called' function.

If you have grasped the concept of ‘calling’ a function you are prepared for a call to more than one function. Consider the following example:

```
#include <stdio.h>
void italy();
void brazil();
void argentina();
int main()
{
    printf( "I am in main\n" );
    italy();
    brazil();
    argentina();
    return 0;
}
void italy()
{
    printf( "I am in italy\n" );
}
void brazil()
{
    printf( "I am in brazil\n" );
}
void argentina()
{
    printf( "I am in argentina\n" );
}
```

The output of the above program when executed would be as under:

```
I am in main
I am in italy
I am in brazil
I am in argentina
```

A number of conclusions can be drawn from this program:

- A C program is a collection of one or more functions.
- If a C program contains only one function, it must be main().
- If a C program contains more than one function, then one (and only one) of these functions must be main(), because program execution always begins with main().
- There is no limit on the number of functions that might be present in a C program.
- Each function in a program is called in the sequence specified by the function calls in main().
- After each function has done its thing, control returns to main(). When main() runs out of statements and function calls, the program ends.

As we have noted earlier, the program execution always begins with main(). Except for this fact, all C functions enjoy a state of perfect equality. No precedence, no priorities, nobody is nobody's boss. One function can call another function it has already called but has in the meantime left temporarily in order to call a third function which will sometime later call the function that has called it, if you understand what I mean. No? Well, let me illustrate with an example.

```
#include <stdio.h>
void italy();
void brazil();
void argentina();
int main()
{
    printf ( "I am in main\n" );
    italy();
    printf ( "I am finally back in main\n" );
    return 0;
}
void italy()
{
    printf ( "I am in italy\n" );
    brazil();
    printf ( "I am back in italy\n" );
}
void brazil()
{
    printf ( "I am in brazil\n" );
    argentina();
}
void argentina()
{
    printf ( "I am in argentina\n" );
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

- (a) A function gets called when the function name is followed by a semicolon ( ; ). For example,

```
argentina();
```

- (b) A function is defined when function name is followed by a pair of braces ( { } ) in which one or more statements may be present. For example,

```
void argentina()
{
    statement 1 ;
    statement 2 ;
    statement 3 ;
}
```

- (c) Any function can be called from any other function. Even main() can be called from other functions. For example,

```
#include <stdio.h>
void message();
int main()
{
message();
return 0;
}
void message()
{
printf("Can't imagine life without C\n");
main();
}
```

- (d) A function can be called any number of times. For example,

```
#include <stdio.h>
void message();
int main()
{
message();
message();
return 0;
}
void message()
{
printf("Jewel Thief!\n");
}
```

- (e) The order in which the functions are defined in a program and the order in which they get called need not necessarily be same. For example,

```
#include <stdio.h>
void message1();
void message2();
int main()
{
message1();
message2();
return 0;
}
void message2()
{
printf("But the butter was bitter\n");
}
```

```
void message1()
{
    printf ( "Mary bought some butter\n" );
}
```

Here, even though **message1()** is getting called before **message2()**, still, **message1()** has been defined after **message2()**. However, it is advisable to define the functions in the same order in which they are called. This makes the program easier to understand.

- (f) A function can call itself. Such a process is called ‘recursion’. We would discuss this aspect of C functions in Chapter 10.

- (g) A function can be called from another function, but a function cannot be defined in another function. Thus, the following program code would be wrong, since **argentina()** is being defined inside another function, **main()**:

```
int main()
{
    printf ( "I am in main\n" );
    void argentina()
    {
        printf ( "I am argentina\n" );
    }
}
```

- (h) There are basically two types of functions:

| Library functions | Ex. printf(), scanf(), etc. |
| User-defined functions | Ex. argentina(), brazil(), etc. |

As the name suggests, library functions are nothing but commonly required functions grouped together and stored in a Library file on the disk. These library of functions come ready-made with development environments like Turbo C, Visual Studio, NetBeans, gcc, etc. The procedure for calling both types of functions is exactly same.

## Why use Functions?

Why write separate functions at all? Why not squeeze the entire logic into one function, **main()**? Two reasons:

- (a) Writing functions avoids rewriting the same code over and over. Suppose you have a section of code in your program that calculates area of a triangle. If later in the program you want to calculate the area of a different triangle, you won't like it if you are required to write the same instructions all over again. Instead, you would prefer to jump to a 'section of code' that calculates area and then jump back to the place from where you left off. This section of code is nothing but a function.

- (b) By using functions it becomes easier to write programs and keep track of what they are doing. If the operation of a program can be divided into separate activities, and each activity placed in a different function, then each could be written and checked more or less independently. Separating the code into modular functions also makes the program easier to design and understand.

What is the moral of the story? Don't try to cram the entire logic in one function. It is a very bad style of programming. Instead, break a program into small units and write functions for each of these isolated subdivisions. Don't hesitate to write functions that are called only once. What is important is that these functions perform some logically isolated task.

## Passing Values between Functions

The functions that we have used so far haven't been very flexible. We call them and they do what they are designed to do. Like our mechanic who always services the motorbike in exactly the same way, we haven't been able to influence the functions in the way they carry out their tasks. It would be nice to have a little more control over what functions do, in the same way it would be nice to be able to tell the mechanic, 'Also change the engine oil, I am going for an outing'. In short, now we want to communicate between the 'calling' and the 'called' functions.

The mechanism used to convey information to the function is the 'argument'. You have unknowingly used the arguments in the printf() and scanf() functions; the format string and the list of variables used inside the parentheses in these functions are arguments. The arguments are sometimes also called 'parameters'.

Consider the following program. In this program, in main() we receive the values of a, b and c through the keyboard and then output the sum of a, b and c. However, the calculation of sum is done in a different function called calsum(). If sum is to be calculated in calsum() and
