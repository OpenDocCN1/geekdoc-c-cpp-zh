that functions should have access to data on a need-to-know basis only, and then strictly through the documented interface as represented by the function prototype. However, one context in which a global variable can be used without reducing program readability is when the global represents a constant. We have been using globally visible macro constants throughout this text, and they have been a help, not a hindrance, in clarifying the meaning of a program. In Fig. 12.7, we see two global names that represent constant data structures. Because we plan to initialize these memory blocks and never change their values, there is no harm in letting our whole program access them. We include the `const` type qualifier in our declarations that define the globals as well as in the `extern` declarations that give additional functions access to the globals. This qualifier notifies the compiler that the program can look at, but not modify, these locations.

Figure 12.7 also shows another storage class that we have met before, namely, `typedef`. Including `typedef` in the set of storage classes is merely a notational convenience. As we saw in Chapter 10, a `typedef` statement does not allocate storage space!

# FIGURE 12.7
Use of Variables
of Storage Class
extern

```
/* fileone.c */
typedef struct {
    double real,
    imag;
} complex_t;
/* Defining declarations of
global structured constant
complex_zero and of global
constant array of month
names */
const complex_t complex_zero
= {0.0, 0.0};
const char *months[12] =
{ "January", "February",
"March", "April", "May",
"June", "July", "August",
"September", "October",
"November", "December"};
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
void
f2_fun1(int x)
{ ... }
/* Compiler-notifying
declaration - no
storage allocated */
extern complex_t
complex_zero,
extern const char
*months[12];
void
f2_fun2(void)
{ ... }
int
f2_fun3(int n)
{ ... }
```