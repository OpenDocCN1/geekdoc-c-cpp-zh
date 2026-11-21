ShowWelcomeMessage() method within the HelloClass program file—before the Main() method header or after the Main() method’s closing brace.

```
using System;
public class HelloClass
{
    // The ShowWelcomeMessage() method could go here
    public static void Main()
    {
        Console.WriteLine("Hello");
    }
    // Alternatively, the ShowWelcomeMessage() method could go here
    // But it cannot go in both places
}
```

Figure 7-3 Placement of methods

If a Main() method calls the ShowWelcomeMessage() method, then you simply use the ShowWelcomeMessage() method’s name as a statement within the body of the Main() method. Figure 7-4 shows the complete program with the method call shaded, and Figure 7-5 shows the output.

```
using System;
public class HelloClass
{
    public static void Main()
    {
        ShowWelcomeMessage();
        Console.WriteLine("Hello");
    }
    public static void ShowWelcomeMessage()
    {
        Console.WriteLine("Welcome");
        Console.WriteLine("It's a pleasure to serve you");
        Console.WriteLine("Enjoy the program");
    }
}
```

Figure 7-4 HelloClass program with Main() method calling the ShowWelcomeMessage() method

The ShowWelcomeMessage() method must be static because it is called from Main(), which is also static, and no object is created to use the ShowWelcomeMessage() method.