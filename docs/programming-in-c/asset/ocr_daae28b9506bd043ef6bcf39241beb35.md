The 4th print statement confirms this. Now we call f3. In spite of the fact that we neither passed an argument nor returned any value from f3, ext_a is known to f3 as 400. Then 100 divides ext_a. Therefore, ext_a will be 4 as confirmed by the fifth print statement.

This program illustrates the concept of external variables in simpler situations where the name of the global variable is not assigned to the function's local variables.

It is perfectly legal to use the same name for different local variables in a function. We can even use the name and declare it as another data type.

For instance, we can define ext_a as a float in another function f11. Then how is the conflict to be resolved? We will reserve the answer to the question for a few minutes.

One should be careful while handling external variables because the variables may be disturbed in a remote corner inadvertently. Global variables when declared on top of main() can be identified easily, and therefore the storage class specifier extern need not be specified in such situations. If it cannot be easily recognized by declaration elsewhere in the program, it should be specified clearly.

The initial value of an external variable is zero, if not assigned. The life of the variable is till the termination of program execution. The scope extends from the point of declaration till the end. It will be stored in memory. Global variables help by facilitating the indirect return of more than one value from a function, but their excessive usage reduces understanding of the program and increases the chance of errors in coding.

# Static Variables

The initial value of static variables is zero unless otherwise specified. This is also stored in memory. Static variables are declared as follows:

+   - static int x, y, z;
+   - static char a; etc.

Static variables are local to the functions and exist till the termination of the program. Therefore, when the program leaves the function, the value of the static variable is not lost. If the program calls the function again, the static variable will execute the function with the value it already possesses. Assume that f1 is a function containing a static variable as given below:

```
main() {
{
    int f1 (-);
    f1 (-);
}
int f1 ( - )
{
    static int var = 0 ;
}
```

When f1 is called the first time, var will be initialized to zero. If var is finally assigned the value 10 at the end of f1, then var = 10 will remain till the program stops execution, and if main calls f1 again, the value of var will not be initialized to 0 again, but will remain as 10. The initialization var = 0 will not have any effect. However var can further be modified depending on the statements in f1. Had it been an auto variable, var would have been initialized each