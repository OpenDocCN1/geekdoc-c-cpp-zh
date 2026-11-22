
```
#include <stdio.h>

void greeter(void);
.
.
.
void greeter()
{
 printf("Hello there. ");
}

```

Listing 4.3 Starting functionprototype.m.

A function prototype is just like the line where you declare a function (the line just before the function body inside curly braces), except that you remove the names of any function arguments (leaving just their types) and end the prototype with a semicolon.

The function prototype is also called the function declaration (as opposed to the function definition, which includes the body of the function).

You can also put function prototypes in header files, whose names end with .h, and then include them with stdio.h as shown in the listings here. That include statement includes the stdio.h header file, which includes prototypes for functions such as printf().

```
#include <stdio.h>

void greeter(void);

int main()
{
 greeter();

 return 0;
}

void greeter()
{
 printf("Hello there. ");
}

```

Listing 4.4 The functionprototype.m program.

### To create a function prototype:

- 1. Create a new program named functionprototype.m.
- 2. In functionprototype.m, enter the code shown in Listing 4.3. This code creates the greeter() function after the main() function and adds a prototype before the main() function so Objective-C knows about the greeter() function.
- 3. Add the main() function to call the greeter() function (Listing 4.4).
- 4. Save functionprototype.m.
- 5. Run the functionprototype.m program. You should see the following: Hello there.

## Passing Arguments to Functions

You can pass data to functions so they can work on that data. For example, you can create a function named adder() that you want to add two integers and display the results.

To indicate which arguments a function takes, you include an argument list in the parentheses following the function name when you define the function. For example, the adder() function takes two arguments: the two integers to add, which we'll name x and y:

```
void adder(int x, int y)
```

Now in the body of the function, you can refer to the first argument as x and the second argument as y.

When you create a function prototype, on the other hand (when you call the function before defining it in your code), you omit the names of the arguments, instead including just the type:

```
void adder(int, int);
```

Now you can write the body of the adder() function to add the two integers, which you can refer to by name, x and y:

```
void adder(int x, int y)
{
    printf("%i + %i = %i", x, y, x + y);
}
```

**Tip**

You specify the type (int here) of every argument in the list just before its name.

### To pass arguments to a function:

- 1. Create a new program named functionargs.m.
- 2. In functionargs.m, enter the code shown in Listing 4.5. This code creates the adder() function.
- 3. Enter the code to specify the main() function and the call to the adder() function to add 5 plus 10 (Listing 4.6).
- 4. Save functionargs.m.
- 5. Run the functionargs.m program. You should see the following: 5 + 10 = 15

```
#include <stdio.h>

void adder(int x, int y)
{
 printf("%i + %i = %i", x, y, x + y);
}

int main()
{
 int value1 = 5, value2 = 10;

 adder(value1, value2);

 return 0;
}
```

Listing 4.6 The functionargs.m program.

## Returning Values from Functions

In addition to passing data to functions, you can have functions return data. They can return a single data item—an integer, for example—or an array or an object.

To indicate that a function returns a value, you specify the type of that data value first in a function definition or declaration. For example, you can alter the adder() function from the previous task to return an integer value holding the sum of the two values passed to it, like this:

```
int adder(int x, int y)
```

To actually return the sum of the two values passed to the adder() function, you use a return statement:

```
int adder(int x, int y)
{
    return x + y;
}
```

That's how it works: to return a value from a function, you place the value you want to return right after the keyword return.

Now when you call the adder() function and pass data to that function, the call itself will be replaced by the function's return value. So to add 5 and 10 and display the results, you can use this code:

```
int value1 = 5, value2 = 10;
printf("%i + %i = %i", value1, value2,
       adder(value1, value2));
```

### To return values from functions:

- 1. Create a new program named functionreturn.m.
- 2. In functionreturn.m, enter the code shown in Listing 4.7. This code creates the adder() function and sets it up to return the sum of the two integers passed to it.
- 3. Add the code to call the adder() function and pass two integers to it (Listing 4.8).
- 4. Save functionreturn.m.
- 5. Run the functionreturn.m program. You should see the following: 5 + 10 = 15

```
#include <stdio.h>

int adder(int x, int y)
{
    return x + y;
}

int main()
{
    int value1 = 5, value2 = 10;

    printf("%i + %i = %i", value1, value2,
           adder(value1, value2));

    return 0;
}
```

Listing 4.8 The functionreturn.m program.

## Using Function Scope

Scope refers to the range of visibility of data items. Functions define their own scope. That is, when you define a variable in a function, it becomes a local variable for that function and takes precedence over other versions of the same variable. For example, you can define an integer named number and set it to 1 like this:

```
int number = 1;
```

And then you can also define an integer named number inside a function:

```
int number = 1;
```

```
void function(void)
{
    int number = 2;
    printf(
    "In the function the number is %i\n",
    number);
}
```

The local version of number will take precedence in the function, so here the printf() statement will display a value of 2 for number. If number hadn't been defined locally in the function, the version from outside the function would have been used, and the printf() statement would have shown a value of 1.

In Objective-C, any code block—that is, code enclosed in curly braces such as function bodies or the bodies of if statements—defines its own scope, so local variables will always take precedence over variables defined outside the code block.

### To use function scope:

- 1. Create a new program named functionscope.m.
- 2. In functionscope.m, enter the code shown in Listing 4.9. This code declares an integer named number displays its value in main(), and then calls a function.

```
#include <stdio.h>
void function(void);
int number = 1;
int main()
{
    printf("In main the number is %i\n",
    number);
    function();
    return 0;
}
.
.
.
```

Listing 4.9 Starting functionscope.m.

```
#include <stdio.h>
void function(void);
int number = 1;
int main()
{
    printf("In main the number is %d\n", number);
    function();
    return 0;
}

void function(void)
{
    int number = 2;
    printf(
    "In the function the number is %d\n",
    number);
    {
    int number = 3;
    printf(
    "In the block the number is %d\n",
    number);
    }
    printf(
    "After the block the number is %d\n",
    number);
}
```

Listing 4.10 The functionscope.m program.

- 3. Add the function that redefines number locally as well as in a code block (Listing 4.10).
- 4. Save functionscope.m.
- 5. Run the functionscope.m program. You should see the following:
  In main the number is 1
  In the function the number is 2
  In the block the number is 3
  After the block the number is 2

## Passing Pointers to Functions

When you pass a pointer to a function, that function can use the pointer to change data in the calling code. For instance, here's an example that passes a pointer to a function that changes a variable:

```
int data = 1;

int* datapointer = &data;

printf("Before changer(), data = %i\n", data);

changer(datapointer);

printf("After changer(), data = %i\n", data);
```

```
void changer(int* pointer)
{
    *pointer = 2;
}
```

### To pass a pointer to a function:

- 1. Create a new program named functionpasspointers.m
- 2. In functionpasspointers.m, enter the code shown in Listing 4.11. This code passes a pointer to a function named changer().

```
#include <stdio.h>
void changer(int*);

int main()
{
    int data = 1;

    int* datapointer = &data;

    printf("Before changer(), data = %i\n", data);

    changer(datapointer);

    printf("After changer(), data = %i\n", data);

    return 0;
    .
    .
    .
}
```

Listing 4.11 Starting functionpasspointers.m.
