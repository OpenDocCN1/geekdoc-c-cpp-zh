The first line of the printMessage function definition tells the compiler that printMessage is the name of the function and that it returns no type (the first use of the keyword void). Unlike methods, you don't put the function's return type inside a set of parentheses. In fact, you get a compiler error if you do.

After telling the compiler that printMessage doesn't return a value, the second use of the keyword void says that it takes no arguments.

Recall that main is a specially recognized name in the Objective-C system that always indicates where the program is to begin execution. There always must be a main. So you can add a main function to the preceding code to end up with a complete program, as shown in Program 13.3.

# **Program 13.3**

```
#import <Foundation/Foundation.h>

void printMessage (void)
{
    NSLog (@"Programming is fun.");
}

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    printMessage ();
    [pool drain];

    return 0;
}
```

# **Program 13.3.4 Output**

Programming is fun.

Program 13.3 consists of two functions: printMessage and main. As mentioned earlier, the idea of calling a function is not new. Because printMessage takes no arguments, you call it simply by listing its name followed by a pair of open and close parentheses.

# **Arguments and Local Variables**

In Chapter 5, "Program Looping," you developed programs for calculating triangular numbers. Here, you define a function to generate a triangular number and call it, appropriately enough, calculateTriangularNumber. As an argument to the function, you specify which triangular number to calculate. The function then calculates the desired number and displays the results. Program 13.4 shows the function to accomplish the task and a main routine to try it.