| Function(s) | Can Access Variables of Class Extern | Reason |
| :--- | :--- | :--- |
| f1_fun1 and f1_fun2 | complex_zero and months | Their definitions follow in the same source file the top-level defining declarations of complex_zero and months. The functions have no parameters or local variables by these names. |
| f1_fun3 | complex_zero only | Its definition follows in the same source file the top-level defining declaration of complex_zero, and it has no parameter or local variable by this name. |
| f2_fun1 | none | Its definition precedes the declarations that notify the compiler of the existence of complex_zero and months. |
| f2_fun2 and f2_fun3 | complex_zero and months | Their definitions follow in the same source file the declarations containing keyword extern that notify the compiler of the existence of global names complex_zero and months. The functions have no parameters or local variables by these names. |

Table 12.1 shows which functions are allowed to access globals complex_zero and months and why. We assume that any local variable declarations affecting access to the globals are shown.

# Storage Classes static and register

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