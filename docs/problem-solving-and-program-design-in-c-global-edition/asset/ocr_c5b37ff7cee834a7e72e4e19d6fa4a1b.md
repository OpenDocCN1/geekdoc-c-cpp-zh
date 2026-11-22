| Reference | Explanation | Value |
|---|---|---|
| num | Direct value of num | 3 |
| nump | Direct value of nump | Pointer to location containing 3 |
| *nump | Indirect value of nump | 3 |

of variable nump is the address of the memory cell where the 3 is stored. If we follow the pointer stored in nump, we can access the value 3, which means that is the indirect value of nump. The reference nump means the direct value of nump. When we apply the indirection or “pointer-following” operator as in the reference *nump, we access the indirect value of nump.

# Pointers as Function Parameters

In Chapter 6, we studied the use of pointers as output parameters of functions. By passing the address of a variable to a function, we give the function a means of storing one of its results in that variable. C defines the & address of operator that gives the programmer access to the address of any simple variable or any array element. Figure 13.2 shows a long division function that has two input parameters, dividend and divisor, and two output parameters, quotientp and remainderp. Variables quotientp and remainderp are both pointers to integer variables, so a call to long_division must pass the addresses of two integer variables, as is done in the highlighted statement of function main: `long_division(40, 3, &quot, &rem);`

# Pointers Representing Functions

In Chapter 5, we learned that a function can be passed as a parameter to another function (see function evaluate in Fig. 5.16 on p. 298). In fact, C represents such a parameter as a pointer to the function’s code, and there is an alternative parameter declaration that makes this pointer use more obvious. In Fig. 5.16, we declared the function parameter as `double f(double f_arg)` C also accepts the following function parameter declaration that makes explicit the fact that the implementation is using a pointer to represent f: `double (*f)(double f_arg)`