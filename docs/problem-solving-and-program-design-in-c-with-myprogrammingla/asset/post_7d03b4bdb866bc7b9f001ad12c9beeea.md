
## FIGURE 12.5 Storage Classes auto and extern as Previously Seen

```
void
fun_one (int arg_one, int arg_two)
{
    int one_local;
    . . .
}

int
fun_two (int a2_one, int a2_two)
{
    int local_var;
    . . .
}

int
main (void)
{
    int num;
    . . .
}
```

global variable a variable that may be accessed by many functions in a program

begins with the keyword extern in the file prior to the first reference. Such a variable can be made accessible to all functions in a program and is therefore sometimes called a **global variable**. Figure 12.6 shows the declaration at the top level of int variable global_var_x of storage class extern in file eg1.c and an extern statement in eg2.c that makes the global variable accessible throughout this file as well. Only the defining declaration, the one in eg1.c, allocates space for global_var_x. A declaration beginning with the keyword extern allocates no memory; it simply provides information for the compiler.

Although there are applications in which global variables are unavoidable, such unrestricted access to a variable is generally regarded as detrimental to a program's readability and maintainability. Global access conflicts with the principle

## FIGURE 12.6 Declaration of a Global Variable

```
/* eg1.c */
int global_var_x;
void afun(int n)
. . .
```

```
/* eg2.c */
extern int global_var_x;
int bfun(int p)
. . .
```

that functions should have access to data on a need-to-know basis only, and then strictly through the documented interface as represented by the function prototype. However, one context in which a global variable can be used without reducing program readability is when the global represents a constant. We have been using globally visible macro constants throughout this text, and they have been a help, not a hindrance, in clarifying the meaning of a program. In Fig. 12.7, we see two global names that represent constant data structures. Because we plan to initialize these memory blocks and never change their values, there is no harm in letting our whole program access them. We include the const type qualifier in our declarations that define the globals as well as in the extern declarations that give additional functions access to the globals. This qualifier notifies the compiler that the program can look at, but not modify, these locations.

Figure 12.7 also shows another storage class that we have met before, namely, typedef. Including typedef in the set of storage classes is merely a notational convenience. As we saw in Chapter 10, a typedef statement does not allocate storage space!

## FIGURE 12.7 Use of Variables of Storage Class extern

```
/* fileone.c */
/*
typedef struct {
double real,
imag;
} complex_t;
/* Defining declarations of
global structured constant
complex_zero and of global
constant array of month
names
*/
const complex_t complex_zero
= {0.0, 0.0};
const char *months[12] =
{ "January", "February",
"March", "April", "May",
"June", "July", "August",
"September", "October",
"November", "December" };
int
f1_fun1(int n)
{ ... }
double
f1_fun2(double x)
{ ... }
char
f1_fun3(char c1, char c2)
{ double months; ... }
```

```
/* filetwo.c */
/* #define's and typedefs
including complex_t */
/*
void
f2_fun1(int x)
{ ... }
/* Compiler-notifying
declaration - no
storage allocation */
/*
extern complex_t
complex_zero;
extern const char
*months[12];
void
f2_fun2(void)
{ ... }
int
f2_fun3(int n)
{ ... }
```

## TABLE 12.1 Functions in Fig. 12.7 with Global Variable Access and Reasons

| Function(s) | Can Access Variables of Class Extern | Reason |
| :--- | :--- | :--- |
| f1_fun1 and f1_fun2 | complex_zero and months | Their definitions follow in the same source file the top-level defining declarations of complex_zero and months. The functions have no parameters or local variables by these names. |
| f1_fun3 | complex_zero only | Its definition follows in the same source file the top-level defining declaration of complex_zero, and it has no parameter or local variable by this name. |
| f2_fun1 | none | Its definition precedes the declarations that notify the compiler of the existence of complex_zero and months. |
| f2_fun2 and f2_fun3 | complex_zero and months | Their definitions follow in the same source file the declarations containing keyword extern that notify the compiler of the existence of global names complex_zero and months. The functions have no parameters or local variables by these names. |

Table 12.1 shows which functions are allowed to access globals complex_zero and months and why. We assume that any local variable declarations affecting access to the globals are shown.

## Storage Classes static and register

static storage class of variables allocated only once, prior to program execution

C's remaining storage classes are static and register. Placing the static keyword at the beginning of a local variable declaration changes the way the variable is allocated. Let's compare variables once and many in the following function fragment:

```
int
fun_frag(int n)
{
    static int once = 0;
    int       many = 0;
    ...
}
```

As a variable of storage class auto, many is allocated space on the stack each time fun_frag is called; for every call many is initialized to zero. Every time fun_frag returns, many is deallocated. In contrast, static variable once is allocated and initialized one time, prior to program execution. It remains allocated until the entire program terminates. If fun_frag changes the value of once, that value is retained between calls to fun_frag.

Using a static local variable to retain data from one call to a function to the next is usually a poor programming practice. If the function's behavior depends on these data, then the function is no longer performing a transformation based solely on its input arguments, and the complexity of its purpose from the program reader's perspective is vastly increased.

One situation in which the use of a static local variable does not degrade readability is in function main, since a return from this function terminates the program. On a system that allocates a relatively small run-time stack, one might wish to declare large arrays as static variables in function main. Then these arrays will not use up stack space.

The final storage class, register, is closely related to storage class auto and may be applied only to local variables and parameters. In fact, C implementations are not required to treat register variables differently from auto variables. Designating that a variable is of storage class register simply alerts the compiler to the fact that this memory cell will be referenced more often than most. By choosing storage class register, the programmer indicates an expectation that the program would run faster if a register, a special high-speed memory location inside the central processor, could be used for the variable. Variables serving as subscripts for large arrays are good candidates for this storage class. Here are declarations of variables in storage classes static and register:

```
static double matrix[50][40];
register int row, col;
```

## EXERCISES FOR SECTION 12.4

### Self-Check

Reread the program in Fig. 10.12 that converts units of measure.

- 1. Identify the storage classes of the following names used in the program:
  - unit_max (first parameter of load_units)
  - found (in function search)
  - convert
  - quantity (in function main)

- 2. For which one of the variables in function search would it be a good idea to request storage class register?

## 12.5 Modifying Functions for Inclusion in a Library

When building a personal library based on functions originally developed for use in a specific context, usually some modifications are advisable. A library function should be as general as possible, so all constants used should be examined to see whether they could be replaced by input parameters. Any restrictions on the library function's parameters should be carefully defined.

In previous work, our functions have dealt with an error either by returning an error code or by displaying an error message and returning a value that should permit continued execution. In some situations, however, it is better not to permit continued processing. For example, manipulation of a large two-dimensional array can be very time-consuming, and it might be pointless to expend this time on a matrix that contains erroneous data. Similarly, if our factorial function is called with a negative number, there is no way it can return a valid answer. Therefore, we might want to print a message and then terminate execution of a program in which this error occurs.

C's exit function from the standard library stdlib can be used in these types of situations to terminate execution prematurely. Calling exit with the argument 1 indicates that some failure led to the exit. Using the value 0 in an exit call implies no such failure, just as a 0 returned from function main indicates successful function completion. The exit function may also use one of the predefined constants EXIT_SUCCESS or EXIT_FAILURE as its return value. These constants are an option for use in the return statement as well, provided that the standard library stdlib is included. Figure 12.8 shows a library form of function factorial that terminates program execution prematurely on a negative input.

The following syntax display describes the exit function.

## FIGURE 12.8 Function factorial with Premature Exit on Negative Data

```
/*
 * Computes n!
 * * n is greater than or equal to zero -- premature exit on negative data
 */
int
factorial(int n)
{
    int i,
        product; /* local variables */

    if (n < 0) {
        printf("\n***Function factorial reports ");
        printf("ERROR: %d! is undefined***\n", n);
        exit(1);
    } else { /* Compute the product n x (n-1) x (n-2) x . . . x 2 x 1 */
        product = 1;
        for (i = n; i > 1; --i) {
            product = product * i;
        }
    }
}
