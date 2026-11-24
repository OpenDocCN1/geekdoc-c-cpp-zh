appear. When the program is executed, however, control begins at the first statement in main, and the program proceeds in logical order (recall that the flow of control is normally sequential, unless it is altered by a control structure statement).¹

When a function call is encountered, control passes to the first statement in that function’s body, with its remaining statements being executed in logical order. After the last statement is executed, control returns to the point immediately following the function call. Because function calls alter the order of execution, functions are considered control structures. FIGURE 8.2 illustrates this physical versus logical ordering of functions. In the figure, functions A, B, and C are written in the physical order A, B, C but are executed in the order C, B, A.

In the Welcome program, execution begins with the first executable statement in the main function (the call to Print2Lines). When Print2Lines is called, control passes to its first statement and subsequent statements in its body. After the last statement in Print2Lines has executed, control returns to main at the point following the call (the output statement that prints “Welcome Home!”).

```
int main()
{
    .
    .
    C();
    B();
    A();
    return 0;
}

void A()
{
    .
    .
}

void B()
{
    .
    .
}

void C()
{
    .
    .
}
```

![](bbox=[0.553, 0.481, 0.853, 0.602])

# FIGURE 8.2 Physical Versus Logical Order of Functions