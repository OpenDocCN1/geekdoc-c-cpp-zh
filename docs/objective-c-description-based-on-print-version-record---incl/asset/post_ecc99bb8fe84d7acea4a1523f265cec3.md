
include $(GNUSTEP_MAKEFILES)/common.make
TOOL_NAME = string
string_OBJC_FILES = string.m
include $(GNUSTEP_MAKEFILES)/tool.make

### Listing 3.16 The GNUmakefile file.

- 3. Save string.m.
- 4. If you're using Linux, UNIX, or Windows, create a makefile named GNUmakefile, as shown in Listing 3.16, and follow the directions in “About Creating NS-Class Objects” earlier in this chapter to compile string.m with the makefile.
- 5. Save GNUmakefile.
- 6. Compile and run the string.m program (in Linux, UNIX, and Windows, you run the program as ./obj/string). You should see the following: Hello there.

## Passing Messages to String Objects

As with other Objective-C objects, you communicate with NSString objects by passing them messages. For example, passing a string the message length returns its length, and passing it the message getSubstringFromIndex: lets you get a substring.

For example, if you want to convert a string that contains an integer to an actual integer, you use the intValue message, which you send like this:

```
printf("The number is %i\n", [numberString intValue]);
```

## To call Objective-C String methods:

- 1. Create a new program named stringtio.m.
- 2. In stringtio.m, enter the code shown in Listing 3.17. This code creates a string named numberString, initializes it, and then sends it the message intValue to convert it to an integer and print that integer.
- 3. Save stringtio.m.
- 4. If you are using Linux, UNIX, or Windows, create a makefile named GNUmakefile, as shown in Listing 3.18, and follow the directions in “About Creating NS-Class Objects” earlier in this chapter to compile stringtio.m with the makefile.
- 5. Save GNUmakefile.
- 6. Compile and run the stringtio.m program (in Linux, UNIX, and Windows, you run the program as ./obj/string).

You should see the following:
The number is 5

```
#include <stdio.h>
#include <Foundation/Foundation.h>

int main(void)
{
    NSString *numberString = @"5";

    printf("The number is %i\n", [numberString
        intValue]);

    return 0;
}
```

### Listing 3.17 Creating stringtio.m.

```
include $(GNUSTEP_MAKEFILES)/common.make

TOOL_NAME = stringtio
stringtio_OBJC_FILES = stringtio.m

include $(GNUSTEP_MAKEFILES)/tool.make
```

### Listing 3.18 The GNUmakefile file.

## Tips

- You can find all the messages NSString objects can take at http://developer.apple.com/mac/library/documentation/Cocoa/Reference/Foundation/Classes/NSString_Class/Reference/NSString.html.
- A function like intValue that's built into an object is called a method.

```
#include <stdio.h>

int main()
{
    enum day
    {
        Sunday,
        Monday,
        Tuesday,
        Wednesday,
        Thursday,
        Friday,
        Saturday
    };

    enum day today = Friday;

    .
    .
    .
}
```

### Listing 3.19 Starting enumeration.m.

## Using Enumerations

Objective-C lets you define your own named types, called enumerations. For example, you can tell Objective-C that an enumeration named day holds values named for the days of the week, like this:

```
enum day
{
    Sunday,
    Monday,
    Tuesday,
    Wednesday,
    Thursday,
    Friday,
    Saturday
};
```

You can then assign a variable of that type to one of those values:

```
enum day today = Friday;
```

## To create an enumeration:

- 1. Create a new program named enumeration.m.
- 2. In enumeration.m, enter the code shown in Listing 3.19.

This code creates the enumeration and assigns the variable today to one of the allowed named values.

- 3. Add the code to test whether today is Friday (Listing 3.20).
- 4. Save enumeration.m.
- 5. Run the enumeration.m program.
- You should see the following:
- Today is Friday.

```
#include <stdio.h>

int main()
{
    enum day
    {
        Sunday,
        Monday,
        Tuesday,
        Wednesday,
        Thursday,
        Friday,
        Saturday
    };

    enum day today = Friday;

    if(today == Friday){
        printf("Today is Friday. ");
    }

    return 0;
}
```

### Listing 3.20 The enumeration.m program.

## CREATING FUNCTIONS

This chapter is all about functions, which are chunks of code you can call to make them run—and they won’t run unless you call them.

So far, the code in the programs we’ve discussed has executed automatically when the programs start. But functions are different; you have to explicitly call a function by name in your code before its code will run. That means that using functions, you can divide your code into smaller parts and conquer technique.

In Objective-C, functions are a crucial stop on the way to building your own objects. Objects let you package both data and functions—called methods when they’re built into objects—together, as you’ll soon see.

Here is an example of how you might create a function named greeter():

```
#include <stdio.h>

void greeter(void)
{
    printf("Hello there.");
}
.
.
.
```

Note the function’s structure: In front of its name (here, greeter), you specify a return type, which indicates the type of the data item that the function can return. Since greeter() doesn't return any data, the return type is void.

Then, in parentheses following the name comes a list of arguments; these are the data items you pass to the function to let it do its work. Since the greeter() function takes no arguments, it uses void for the argument list as well. Then comes the body of the function—the actual code that runs when you call the function—enclosed in curly braces: { and }. In this case, the greeter() function simply displays a message: “Hello there.”

The whole thing—the line that gives the function's return type, name, and argument list, as well as the body of the function—is called the function's definition.

You can call the greeter() function by name to run it from the code in main()—which itself is a function:

```
#include <stdio.h>

void greeter()
{
    printf("Hello there.");
}

int main()
{
    greeter();
    return 0;
}
```

Now when your program runs, it will start automatically by calling the main() function. The code in the main() function includes a call to the greeter() function, which then will display its message. Nice.

You'll get the full story on functions here: how to pass data to them, how to return data from them, how to pass pointers to them to access the data in the calling code directly, how to make them call themselves (a process called recursion), and how to set up pointers to them and then call them using those pointers.

```
#include <stdio.h>

void greeter()
{
    printf("Hello there.");
}

.
.
.
```

### Listing 4.1 Starting function.m.

```
#include <stdio.h>

void greeter()
{
    printf("Hello there.");
}

int main()
{
    greeter();
    return 0;
}
```

### Listing 4.2 The function.m program.

## Defining a Function

In this first task, we’ll put to work the example introduced in the chapter opener: the greeter() function.

## To create a function:

- 1. Create a new program named function.m.
- 2. In function.m, enter the code shown in Listing 4.1. This code creates the greeter() function.
- 3. Add the code shown in Listing 4.2. This code adds the main() function and the call to the greeter() function.
- 4. Save function.m.
- 5. Run the function.m program. You should see the following: Hello there.

## Declaring Functions Using Prototypes

In the previous example, we defined the function in the code before calling it, so Objective-C knew about the `greeter()` function before it was called. But the function definition can also come after the call to that function in your code, like this:

```
#include <stdio.h>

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

In this case, you must tell Objective-C about the `greeter()` function with a function prototype:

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
