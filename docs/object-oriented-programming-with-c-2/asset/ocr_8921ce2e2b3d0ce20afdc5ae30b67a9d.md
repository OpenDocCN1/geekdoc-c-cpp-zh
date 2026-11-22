The variable a has been declared to be a static variable. These static variables declared within the body of the functions are characterized by the following properties:

+   1. They get created on the entry into their enclosing function.
+   2. They are not destroyed on the function's exit.
+   3. They are initialized to 0 by default. However, the default can be defeated by initializing them with our own values.
+   4. They are not reinitialized on the re-entry into the function. The previous values persist.
+   5. They are visible within the function only.
+   6. Their lifetime is the duration of the entire program's duration.
+   7. They can be declared either within or outside of functions.

# Register storage class:

In order to understand the significance of register storage class, it is better to be aware of the roles of memory and CPU in relation to programs and data. Memory acts as workspace for programs and data. This is where, programs and data are stored. CPU plays the role of instruction executor. CPU needs to fetch instructions and the required data from memory before acting upon them. The register storage class enables us to tell the compiler that some variables are to be stored in CPU general purpose registers themselves, CPU can thus act upon these data readily without requiring to fetch from memory resulting in increase in the speed of execution of the program.

**Note:** Only the local variables of type int, char can be declared with the keyword register. The no. of register storage class variables is limited by the available no. of general purpose registers. However, if the no. of variables exceeds the limit, C compiler itself converts the remaining as auto variables.

```
void f1()
{
register int i j;
}
```

variables i and j are allocated two registers:

# Extern storage class:

In some situations, some variables need to be accessed by more than one function. Variables belonging to extern storage class serve this purpose. Since the variables are accessible by more than one function, the variables are called global variables. Variables belonging to extern storage class are characterized by the following properties:

+   1. They are declared outside of functions.
+   2. The area of their existence is from the point of declaration till the end of the program. That is, all the functions defined after the variables declaration can access the variables. However, there is an exception to this fact. If a function has a local variable with the same name as that of the global variable, as far as the function is concerned, the local variable is given more priority. That is, global variable value can not be accessed.
+   3. Their lifetime is the duration of the entire program. That is, they are created when the program is launched for execution and destroyed when the program is exited.

```
int i = 10;
void f1()
{
cout << i;
}
```