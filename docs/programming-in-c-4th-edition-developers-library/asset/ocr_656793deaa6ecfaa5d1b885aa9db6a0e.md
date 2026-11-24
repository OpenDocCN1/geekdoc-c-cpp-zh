In other words, the value an automatic variable has when a function finishes execution is guaranteed not to exist the next time the function is called.

If you place the word static in front of a variable declaration, you are in an entirely new ballgame. The word static in C refers not to an electric charge, but rather to the notion of something that has no movement. This is the key to the concept of a static variable—it does not come and go as the function is called and returns. This implies that the value a static variable has upon leaving a function is the same value that variable will have the next time the function is called.

Static variables also differ with respect to their initialization. A static, local variable is initialized only once at the start of overall program execution—and not each time that the function is called. Furthermore, the initial value specified for a static variable must be a simple constant or constant expression. Static variables also have default initial values of zero, unlike automatic variables, which have no default initial value.

In the function auto_static (), which is defined as follows:

```
void auto_static (void)
{
    static int staticVar = 100;
    .
    .
    .
}
```

the value of staticVar is initialized to 100 only once when program execution begins. To set its value to 100 each time the function is executed, an explicit assignment statement is needed, as in

```
void auto_static (void)
{
    static int staticVar;

    staticVar = 100;
    .
    .
    .
}
```

Of course, reinitializing staticVar this way defeats the purpose of using a static variable in the first place.

Program 7.16 should help make the concepts of automatic and static variables a bit clearer.

Program 7.16 Illustrating Static and Automatic Variables
Click here to view code image