![](bbox=[0.18, 0.1, 0.88, 0.47])

Figure 5.1: Create a new Project

+   3. Name the new project Pattern_Ex.

+   4. Edit the Program.cs file to resemble the following code:

```
using System;

namespace Pattern_Ex
{
    class Program
    {
        static void Main(string[] args)
        {
            char c = 't';
            if ((c is >= 'a' and <= 'z') or (>= 'A' and <= 'Z')))
                Console.WriteLine("Alphabetical Letter");
        }
    }
}
```

There may be errors due to the fact that we are using .NET 5 or higher to be compatible with C#.