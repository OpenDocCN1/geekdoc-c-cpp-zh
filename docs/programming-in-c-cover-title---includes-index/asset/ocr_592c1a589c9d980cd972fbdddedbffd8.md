the CPU registers are limited in number and some registers can hold only specific type of data (such as floating point numbers), the number of register storage class specifiers that will actually have any effect depends upon the machine on which the program will be executed. Also, in some cases, it might actually be slower to keep a variable in a register because that register will then become unavailable for other purposes, or because the variable is not used enough to justify the overhead of loading and storing it in CPU register.

Therefore, when should the register storage class specifier be used?
The answer is never, with most modern compilers. Modern C compilers are so advanced that they usually make better decisions than the programmer about which variables should be stored in the registers. In fact, many compilers actually ignore the register storage class specifier, which is perfectly legal, because it is only a hint and not a directive.

# 21. What is meant by initialization and assignment? What are the different types of initializations?

First time assignment at the time of definition is called initialization. Assigning a value to an identifier after initialization is treated as assignment. Initialization is classified according to two criteria:

+   1. Whether it is done by the system or by the user (implicit/explicit initialization).
+   2. Whether it is done at the run time or at the compile time.

| Implicit/explicit Initialization | Run-time/compile-time initialization |
| :--- | :--- |
| 1. In an initialization statement, if the value of initialization is implicitly provided by the system and not by the user, then it is known as **implicit initialization**. Only extern and static variables are guaranteed to be implicitly initialized.

2. In an initialization statement, if the value of initialization is explicitly provided by the user, then it is known as **explicit initialization**.

**For example:**
static int a; //(←Implicitly initialized
int a=20; //(←Explicit initialization | 1. In an initialization statement, if the value of initialization can be determined at the compile time, then it is called **compile-time initialization**.

2. In an initialization statement, if the value of initialization can only be determined at the run time, then it is called **run-time initialization**.

**For example:**
int a=20; //(←Compile-time initialization
int a=sqrt(4); //(←Run-time initialization |

# 22. I know that a case label should be a constant expression of integral type. I have written the following piece of code. The compiler is not accepting it and is showing an error “Constant expression required”, although I have made lab, a constant by using const qualifier. Why?

```
main()
{
const int lab=sqrt(4);
int expr=2;
switch(expr)
{
case lab:
printf("Initializations are of two types");
case 3:
printf("Case labels should be constant expression known at the compile time");
}
}
```