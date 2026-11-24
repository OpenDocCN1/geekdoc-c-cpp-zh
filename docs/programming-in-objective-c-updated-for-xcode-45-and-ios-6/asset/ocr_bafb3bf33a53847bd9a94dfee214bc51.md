# Chapter 10 More on Variables and Data Types

When dealing with external variables, you can declare a variable as **extern** in many places, but you can define it only once.

Consider a small program example to illustrate the use of external variables. Suppose we have defined a class called Foo, and we type the following code into a file called main.m.

```
#import "Foo.h"

int gGlobalVar = 5;

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    Foo *myFoo = [[Foo alloc] init];
    NSLog (@"vi, gGlobalVar");

    [myFoo setGlobalVar: 100];
    NSLog (@"%i", gGlobalVar);
    [myFoo release];
    [pool drain];

    return 0;
}
```

The definition of the global variable gGlobalVar in the previous program makes its value accessible by any method (or function) that uses an appropriate extern declaration.

Suppose your Foo method setGlobalVar: looks like this:

```
-(void) setGlobalVar: (int) val
{
    extern int globalVar;
    globalVar = val;
}
```

This program would produce the following output:

```
5
100
```

This would verify that the method setGlobalVar: is capable of accessing and changing the value of the external variable gGlobalVar.

If many methods needed to access the value of gGlobalVar, making the extern declaration just once at the front of the file would be easier. However, if only one method or a small number of methods needed to access this variable, there would be something to be said for making separate extern declarations in each such method; it would make the program more organized and would isolate the use of the particular variable to those functions that actually used it. Note that if the variable is defined inside the file contain-