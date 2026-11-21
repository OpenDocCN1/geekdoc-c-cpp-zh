Writing a get accessor allows you to use a property like you would a simple variable. For example, a declared Employee's ID number can be displayed with the following:

```
Console.WriteLine("ID number is {0}", myChef.IdNumber);
```

The expression myChef.IdNumber (using the field name that starts with a lowercase i) would not be allowed in a client program because idNumber is private; however, the public get accessor of the property allows myChef.IdNumber to be displayed. Figure 7-7 shows a complete application that uses the modified class in Figure 7-6. Figure 7-8 shows the output.

```
using System;
public class CreateEmployee2
{
   public static void Main()
   {
      Employee myChef = new Employee();
      myChef.IdNumber = 2345;
      Console.WriteLine("ID number is {0}",
         myChef.IdNumber);
      myChef.WelcomeMessage();
   }
}
```

Figure 7-7 The CreateEmployee2 application that uses the Employee class containing a property

![](bbox=[0.203, 0.563, 0.622, 0.722])

Figure 7-8 Output of the CreateEmployee2 application

At this point, declaring get and set accessors that do nothing except retrieve a value from a field or assign a value to one might seem like a lot of work for very little payoff. After all, if a class field was public instead of private, you would just use it directly and avoid the work of creating the property. However, it is conventional (and consistent with object-oriented principles) to make class fields private and allow accessors to manipulate them only as you deem appropriate. Keeping data hidden is an important feature of object-oriented programming, as is controlling how data values are set and used. Additionally, you can customize accessors to suit the restrictions you want to impose on