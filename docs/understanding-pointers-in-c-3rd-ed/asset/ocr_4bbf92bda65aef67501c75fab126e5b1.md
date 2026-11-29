# Pointers and Strings

Suppose we wish to store "Hello". We may either store it in a string or we may ask the C compiler to store it at some location in memory and assign the address of the string in a char pointer. This is shown below:

```
```c
char str[] = "Hello";
char *p = "Hello";
```
```

There is a subtle difference in usage of these two forms. For example, we cannot assign a string to another, whereas, we can assign a char pointer to another char pointer. This is shown in the following program.

```
```c
/* Program 39 */
main()
{
 char str1[] = "Hello";
 char str2[10];
 char *s = "Good Morning";
 char *q;
 str2 = str1 ; /* error */
 q = s ; /* works */
}
```
```

Also, once a string has been defined it cannot be initialised to another set of characters. Unlike strings, such an operation is perfectly valid with char pointers.

```
```c
/* Program 40 */
main()
{
 char str1[] = "Hello";
 char *p = "Hello";
```
```

```
```c
str1 = "Bye" ; /* error */
p = "Bye" ; /* works */
}
```
```

# The const Qualifier

The keyword **const** (for constant), if present, precedes the type of a variable. It specifies that the value of the variable will not change throughout the program. Any attempt to alter the value of the variable defined with this qualifier will result into an error message from compiler. **const** is usually used to replace #defined constants.

**const** qualifier ensures that your program does not inadvertently alter a variable that you intended to be a constant. It also reminds anybody reading the program listing that the variable is not intended to change. Variables with this qualifier are often named in all uppercase, as a reminder that they are constants. The following program shows the usage of **const**.

```
```c
/* Program 41 */
main()
{
 float r, a;
 const float PI = 3.14 ;
 printf ( "\nEnter radius: " );
 scanf ( "%f", &r );
 a = PI * r * r ;
 printf ( "Area of circle = %f", a );
}
```
```