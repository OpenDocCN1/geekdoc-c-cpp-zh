The argument list in the last function call matches the corresponding parameter list in its number and type of arguments, so no syntax error message would be generated. However, the output would be wrong because the first two arguments are switched. If a function has two parameters of the same data type, you must be careful that the arguments appear in the correct order.

# SOFTWARE ENGINEERING TIP Conceptual Versus Physical Hiding of a Function Implementation

![](bbox=[0.57, 0.21, 0.81, 0.38])

In many programming languages, the encapsulation of an implementation is purely conceptual. If you want to know how a function is implemented, you simply look at the function body. C++, however, permits function implementations to be written and stored separately from main.

Larger C++ programs are usually split into separate files. One file might contain the source code for main; another file, the source for two functions invoked by main; and so on. This organization is called a multifile program. To translate the source code into object code, the compiler is invoked for each file. A program called the linker then collects all the resulting object code into a single executable program.

When you write a program that invokes a function located in another file, it isn't necessary for that function's source code to be available. You just need to include a function prototype so that the compiler can check the syntax of the call. After the compiler finishes its work, the linker finds the object code for that function and links it with your main function's object code. We do this kind of thing all the time when we invoke library functions. C++ systems supply only the object code—not the source code—for library functions like sqrt. The source code for their implementations is physically hidden from view.

One advantage of physical hiding is that it helps the programmer avoid the temptation to take advantage of any unusual features of a function's implementation. For example, suppose we want a program to read temperatures and output activities repeatedly. Knowing that the GetTemp function reads that data doesn't perform range checking on the input value, we might be tempted to use –1000 as a sentinel for the loop reading temperatures:

```
int main()
{
    int temperature;
    GetTemp(temperature);
    while (temperature != -1000)
    {
        PrintActivity(temperature);
        GetTemp(temperature);
    }
    return 0;
}
```