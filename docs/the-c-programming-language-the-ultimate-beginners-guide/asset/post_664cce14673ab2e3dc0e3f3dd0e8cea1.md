
You can better observe how the nested loops execute in the output. First, loop $A$—the outer loop—executes. Then, the inner loop outputs the values 0 through 9. It is then followed by loop $B$, which also outputs 0 through 9, and so forth. Take a look at the code below:

```c
#include <stdio.h>

int main()
{
    char ch, t;

    printf("Type a letter 'a' to 'z': ");
    scanf("%c", &ch);

    for(t='a';t<='z';t++)
    {
        putchar(t);
    }
    putchar('\n');

    return(0);
}
```

Input is prompted and then the alphabet is displayed. What we'd like you to think about doing is how to stop the loop when the letter input is equal to variable $t$ in the loop. You don't need to change the four statements to make that happen. Instead, you need to put statements within the loop that would bust out of the loop when the character is input.

The key is to use an *if* test and follow that with a *break* statement. Take a look at the solution below:

```c
#include <stdio.h>

int main()
{
    char ch, t;

    printf("Type a letter 'a' to 'z': ");
    scanf("%c", &ch);

    for(t='a';t<='z';t++)
    {
        putchar(t);
        if( t == ch )
            break;
    }
    putchar('\n');

    return(0);
}
```

At line 13, add if(t == ch) and then break. If you don't put the two equal signs in there, what you get is an assignment. In C, assignments always evaluate true. Don't forget about the semi-colon after the break statement. Save, build and run the code.

Remember to check these two items in a for statement: the looping condition and the iteration. If either is off, the loop would go on forever. The compiler doesn't check for flaws in logic. That's your job. A good tip is to read the for statement. Set t equal to character a. While t is less than or equal to character z, increment t.

If you change the condition to just t=z for example, it would evaluate true and the loop would run forever. So watch your conditions and your iterations.

## Chapter 8: Anatomy of a Function

The C library is brimming with functions. These functions do a lot of things, but perhaps not everything you need for your programs. Therefore, when necessary, you can concoct your own C language functions. In fact, most programmers have dozens, if not hundreds of their own functions.

In this chapter, we introduce you to the function. You’ll see how to setup and prototype a function, how to call or access the function, and how to bail out of a function early. Like everything in the C language, a function has a certain style, and various etiquettes must be followed to add a function to your code.

A function has a type, a name, and arguments in parenthesis. A *type* is a value returned by the function—its output. The *name* is a unique name that identifies the function. The *arguments* are zero, one, or more values passed to the function—its input. Below, the alpha function has no input or output, which is valid in the C language. Therefore, it is a void function.

`void alpha(void)`

Void is a variable type, which means “I have no variable type.” Function count is an integer function. It generates or returns integer values. It requires no input, and therefore has no arguments.

`int count(void)`

Function hangUp returns no values, so it’s a void function. It does, however, accept a single character as input. The character is an argument. It is referenced by variable *ch*. Before you can use a function, it must be introduced to the compiler. That way the compiler can check its arguments to ensure that it is being used properly.

Functions are called by their name, and then a parenthesis. When a function is called, control passes to the function’s statements. Then, when the function is over, flow continues with the statement after the function call. The code below contains two functions:

```c
#include <stdio.h>

void blorf(void);

int main ()
{
    puts("The main () function always runs first");
    blorf();
    puts("Thanks, blorf()");

    return(0);
}
```

The main function is required in every C program. You also see the *blorf* function. Line 3 prototypes the *blorf* function. This informs the compiler of the function type and arguments. The compiler can confirm that the function is being used properly by checking the prototype. Also, the prototype is a statement. It ends in a semi-colon.

Line 8 calls the function. It has no arguments, so the parenthesis is empty. The function itself is found at line 14. This is effectively a repeat of the prototype minus the semi-colon. The statements belonging to the function are enclosed in curly brackets. Now build and run the code.

To call the function again, you simply specify it again. Duplicate line 8 to line 9.

```c
#include <stdio.h>

void blorf(void);

int main ()
{
    puts("The main () function always runs first");
    blorf();
    blorf();
    puts("Thanks, blorf()");

    return(0);
}
```

Save, build and run the code. As you can see, the output appears twice. The prototype works like a definition for the function, describing how to use it before it appears in the code. You can avoid specifying a prototype, but only when you write the function before it is used. To see an example, take a look at the code below:

```c
#include <stdio.h>

void soup(void)
{
    puts("Pea green soup!");
}

int main()
{
    printf("For breakfast I had ");
    soup();
    printf("For lunch I had ");
    soup();

    return(0);
}
```

The *soup* function appears above the *main* function. That's okay because the compiler still sees them in a program, and it is always the first function that is executed in the program. What is missing here is the prototype for the *soup* function. Build and run the code.

As you can see, the code outputs text as expected. But try this: move the *soup* function after the *main* function like so:

```c
#include <stdio.h>

int main()
{
    printf("For breakfast I had ");
    soup();
    printf("For lunch I had ");
    soup();

    return(0);
}

void soup(void)
{
    puts("Pea green soup!");
}
```

Save and build the code. On most computers, you'll see one warning. Your compiler may report the misdeeds in a different manner. Either way, it is not good. You have to add the prototype. Go ahead and move *void soup(void)* above the main function.

```c
#include <stdio.h>

void soup(void);

int main()
{
    printf("For breakfast I had ");
    soup();
    printf("For lunch I had ");
    soup();

    return(0);
}

void soup(void)
{
    puts("Pea green soup!");
}
```

Now, there are no errors, and the output is the same as it originally was. Take a look at the code below:

```c
#include <stdio.h>

void cheers(void);

int main()
{
    puts("Everyone gets free dinner!");
    cheers();
    puts("Everyone gets free dessert!");
    cheers();
    puts("Everyone pays higher taxes!");
    return(0);
}

void cheers(void)
{
    int x;

    for(x=0;x<3;x++)
        printf("Huzzah! ");
    putchar('\n');
}
```

In this code, the *cheers* function contains its own variable—*x* at line 17. This variable is used only in the function here, to repeat the string three times. Build and run the code. You cannot reference variable *x* outside of its function. To prove it, insert a line above line 11 that displays its value.
