```
using System;
public class OptionalParameterDemo
{
    public static void Main()
    {
        Console.Write("Using 2 arguments: ");
        DisplaySize(4, 6);
        Console.Write("Using 3 arguments: ");
        DisplaySize(4, 6, 8);
    }
    public static void DisplaySize(int length, int width, int height = 1)
    {
        int area = length * width * height;
        Console.WriteLine("Size is {0}", area);
    }
}
```

Figure 8-17 The OptionalParameterDemo class

![](bbox=[0.07, 0.39, 0.56, 0.56])

Figure 8-18 Execution of the OptionalParameterDemo program

If you assign a default value to any variable in a method's parameter list, then all parameters to the right of that parameter must also have default values. Table 8-2 shows some examples of valid and invalid method declarations.

| Method declaration | Explanation |
| :--- | :--- |
| public static void M1(int a, int b, int c, int d = 10) | Valid. The first three parameters are mandatory and the last one is optional. |
| public static void M2(int a, int b = 3, int c) | Invalid. Because b has a default value, c must also have one. |
| public static void M3(int a = 3, int b = 4, int c = 5) | Valid. All parameters are optional. |
| public static void M4(int a, int b, int c) | Valid. All parameters are mandatory. |
| public static void M5(int a = 4, int b, int c = 8) | Invalid. Because a has a default value, both b and c must have default values. |