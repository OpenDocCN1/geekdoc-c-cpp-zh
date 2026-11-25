
| Operator | Description |
|---|---|
| && | logical "and" |
| || | logical inclusive "or" |
| ! | logical "not" |

## Table 1.4 Logical operators in C++

```
switch (c) {
 case 1: cout << "Sunday" << endl;
 break;
 case 2: cout << "Monday" << endl;
 break;
 case 3: cout << "Tuesday" << endl;
 break;
 case 4: cout << "Wednesday" << endl;
 break;
 case 5: cout << "Thursday" << endl;
 break;
 case 6: cout << "Friday" << endl;
 break;
 case 7: cout << "Saturday" << endl;
 break;
 default: cout << "Invalid input" << endl;
 break;
 }
```

## Listing 1.3: Example usage of a switch statement

```
if (x>y) {
 cout << x << endl;
 }
else {
 cout << y << endl;
 }
```

will print the greater of x and y. Each block delimited by curly brackets { } may contain any number of statements, including nested if/else statements (or other control flow statements). The else block may be omitted. If only one statement follows if or else, the brackets may be omitted, i.e.

Conditional execution with multiple cases can be implemented using a switch statement, as demonstrated in Listing 1.3. Execution jumps to the case, which matches the value of the variable on which the switch statement conditions. If no match is found, execution jumps to the default label. Note that if the break; statement at the end of each case is removed, execution would simply continue until a break; is encountered or the switch statement ends. Thus if c is 5 in Listing 1.3, the program will print “Thursday”; however, if the break; statements are removed, it will print

- Thursday
- Friday
- Saturday
- Invalid input

Loops may be implemented using either for, while or do/while. The syntax of a for loop is

```
for (initialisation; continuation condition; step expression)
{
    program statement;
    ...
}
```

The initialisation expression is executed prior to entry into the loop. The program statements in the body of the loop (delimited by the brackets { }) are repeatedly executed as long as the continuation condition evaluates to true. The step expression is evaluated at the end of each iteration of the loop. Thus

```
for (i=1; i<=10; i++) cout << i << endl;   (1.3)
```

prints all integers from 1 to 10. Note that if the body of the loop consists of only one statement, the brackets { } are not required. Initialisation, continuation condition and/or step expression may be omitted and a break statement is an alternative way of terminating the loop. Thus

```
i = 1; // replaces initialisation
for (;;) {
    cout << i << endl;
    i = i + 1; // replaces step expression
    if (i>10) break; // replaces continuation condition
}
```

achieves the same outcome as (1.3), though in a somewhat less elegant manner.

The syntax for a while loop is

```
while (continuation condition) {
    program statement;
    ...
}
```

where the program statements in the body of the loop are repeatedly executed as long as the continuation condition evaluates to true. The equivalent statements to (1.3) using a while loop are

```
i = 1;
while (i<=10) cout << i++ << endl;
```

Alternatively, one can have the continuation condition evaluated at the end of the loop using do/while, i.e.

```
do {
    program statement;
    ...
} while (continuation condition)
```

Implementing the equivalent of (1.3),

```
int i = 1;
do {
    cout << i++ << endl; } while (i<10);
```

The difference between a while loop and a do/while loop is that the body of a do/while loop is executed at least once, because the continuation condition is evaluated at the end of the loop, whereas the body of a while loop will not be executed at all if the continuation condition initially evaluates to false.

## 1.2.4 Functions

Functions allow us to structure our programs by packaging the implementation of (often repeatedly required) tasks in subprograms with a well-defined interface. Here it is important to distinguish between function declaration and definition (implementation). A function must be declared before it can be used. The declarations of functions not defined, but used in a particular source file, are typically imported into that source file by an #include of the appropriate header file. For example, the statement

```
double my_function(double x, int i);
```

declares my_function() to take two arguments, the first of which is of type double, the second of type int. The type keyword double preceding the function name declares the return value of the function to be of type double. If the function does not return any value, this is indicated by the keyword void preceding the function name in the declaration.

A function is defined (i.e. implemented) in a block of program statements (delimited by curly brackets { }) following a declaration of the function^8, e.g.

```
int sum (int a, int b)
{
    return a + b;
}
```

The statement return expr; causes the function to exit and return the value of the expression expr. Note that return may be used anywhere inside the function, e.g.

```
int max(int a, int b)
{
    if (a>b) return a;
    else return b;
}
```

As they are declared above, the functions my_function(), sum() and max() are passed their arguments by value. The program funccall.cpp on the website presents three alternative ways of passing function arguments: by value, by reference and by pointer. Passing an argument by value has the effect of creating a new variable with this value. This variable exists only inside the called function and any modifications to its value do not have any effect outside the scope of the function. In contrast, an argument passed by reference is a handle on an existing variable; thus any modifications made to the variable inside the called function persist after the function exits. Similarly, if an argument is passed by pointer, any modifications to the value of variable to which the pointer points will also persist.

Function return types may also be declared as references or pointers. This becomes particularly useful in combination with some object-oriented features of the language, so we defer examples of this until Section 1.3.1. As a function body represents a { }-delimited scope, any variables declared inside a function are local to this function and exist only while the function is being executed. The value of such local variables can be made to persist between function calls using the keyword static in the variable declaration. The program Static.cpp on the website gives an example of this.

## 1.2.5 Dynamic memory allocation

As discussed previously, the subscripting operator [ ] allows us to declare arrays like

```
double my_array[4];
```

However, such declarations are only valid if the array size is a constant known at compile time. To create arrays of variable size known only at run time, memory must be allocated dynamically using the new operator. The following code creates an array of n double precision floating point numbers (where n is an integer):

```
double* my_array = new double[n];
```

We can then use my_array in the same way as if it were declared using (1.4), e.g. (provided that n > 3)

```
my_array[3] = 3.14;
```

or, equivalently, as a pointer,

```
*(my_array + 3) = 3.14;
```

Memory allocated using the new operator must be deallocated when it is no longer required — otherwise our program has what is called a memory leak, using more and more computer memory until no more is available. The deallocation operator is delete, i.e. to deallocate the memory allocated above,

```
delete[] my_array;
```

where the square brackets appended to `delete` indicate that an array is to be deallocated.

Memory can also be allocated for non-array types, e.g.

```
double* px = new double;
```

allocates memory for one variable of the type `double`. This is not very useful for the built-in fundamental types, but is often used to instantiate classes (see Section 1.3.1, below). Memory allocated in this way is correspondingly deallocated via

```
delete px;
```

**Important warning:** Mistakes in memory management are one of the most common causes of C++ program crashes (or seemingly inexplicable program behaviour). This includes

- Writing values to an array beyond its allocated length, e.g.

```
double* my_array = new double[4];
my_array[4] = 1.0;
```

- Writing values to or `delete`-ing an array, which has not been successfully allocated. Especially when allocating large arrays one should always check the pointer returned by the `new` operator. An unsuccessful memory allocation request returns a `NULL` (value zero) pointer. For example, the following is one safe way to proceed:

```
double* my_array;
if (NULL != (my_array = new double [n])) {
... // perform some operations using my_array
delete[] my_array; }
```

Memory management caused headaches for a generation of programmers in C, the non-object-oriented precursor of C++. Luckily, the object-oriented features of C++ allows us to encapsulate this in programmer-defined types, obviating the need to worry about memory management (too much) when writing higher-level programs.

## 1.3 Object-oriented features of C++

The C++ language provides support for the key concepts of object-oriented programming, including

- aggregation and encapsulation

- operator overloading

- inheritance and polymorphism

Each of these concepts will be discussed below. Furthermore, using templates to create meta-types and exceptions to handle errors will also be covered. The
