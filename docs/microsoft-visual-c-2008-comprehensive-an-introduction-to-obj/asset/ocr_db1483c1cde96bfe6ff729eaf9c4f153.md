> > NOTE Using a real-world analogy, you know that people with the same name living in different places are not the same person. Changes in the life of Jane Doe in Maine, such as a raise or a department transfer, have no effect on Jane Doe in Vermont. The same is true of like-named variables located in different methods.

Figure 6-20 shows a program that declares a variable named var, assigns 4 to it, prints it, and passes it to a method that accepts a value parameter. The method assigns a new value, 777, to the formal, passed parameter and prints it. When control returns to the Main() method, the value of var remains 4. Changing the value of var within the MethodWithValueParam() method has no effect on var in Main(). Even though both methods contain a variable named var, they represent two separate variables, each with its own memory location. Figure 6-21 shows the output.

```
using System;
public class ParameterDemol
{
    public static void Main()
    {
        int var = 4;
        Console.WriteLine("In Main var is {0}", var);
        MethodWithValueParam(var);
        Console.WriteLine("In Main var is {0}", var);
    }
    public static void MethodWithValueParam(int var)
    {
        var = 777;
        Console.WriteLine("In MethodWithValueParam, param is {0}", var);
    }
}
```

Figure 6-20 Program calling method with a value parameter

> > NOTE A variable that is used as an argument to a method with a value parameter must have a value assigned to it. If it does not, the program will not compile.

![](bbox=[0.206, 0.673, 0.59, 0.826])

Figure 6-21 Output of ParameterDemol program

> > NOTE Programmers say that a value parameter is used for “in” parameter passing—that is, values for these parameters go into a method, but modifications to them do not come “out.”