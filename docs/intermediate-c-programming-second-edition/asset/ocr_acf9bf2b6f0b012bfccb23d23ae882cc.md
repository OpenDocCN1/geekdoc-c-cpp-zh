Every C program has stack memory to control the flow of execution. Almost all computer programming languages employ this scheme.

As our three-function program executes, the call stack may appear as follows: When f3 calls f2, the line number after calling f2 (RL A) is pushed to the call stack.

| line number (14) after calling f2, i.e., RL A |

When f2 calls f1, the line number after calling f1 (RL B) is pushed to the call stack.

| line number (8) after calling f1, i.e., RL B |
| line number (14) after calling f2, i.e., RL A |

When f1 finishes, the line number 8 is popped and the program continues at this line number. The call stack now has line number 14.

| line number (14) after calling f2, i.e., RL A |

When f2 finishes, the line number 14 is popped and the program continues at this line number. Programmers do not need to worry about marking return locations; the compiler inserts appropriate code to do this. It is instructive to note why the stack must store the return locations. Consider this example:

```
void f1(void)
{
    // ...
}
void f2(void)
{
    f1();
    // RL A
    // some statements ...
    f1();
    // RL B
    // ...
}
```

Function f1 is called in two different locations (line 7 and line 10). When f1 is called the first time, the program continues from line 8 (RL A) after f1 finishes. When f1 is called the second time, the program continues from line 11 (RL B) after f1 finishes. A call stack can manage the situation when the same function (f1) is called from multiple places.

# ## 2.3.2 Function Arguments

The Merriam-Webster Dictionary defines an argument as “one of the independent variables upon whose value that of a function depends”. For a mathematical function, such as f(x, y, z), the variables x, y, and z are the arguments of the function f. In C programs, functions have a similar syntax. Consider the following example:

```
void f1(int a, char b, double c)
{
    // ...
}
```