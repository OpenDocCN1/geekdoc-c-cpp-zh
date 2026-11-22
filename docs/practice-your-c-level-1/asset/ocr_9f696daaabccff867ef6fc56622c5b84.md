```
static void Main(string[] args)
{
    string s1 = null;
    string s2 = s1.Substring(5, 3);
    Console.WriteLine(s2);
    Console.ReadKey();
}
```

The program stops running, due to the exception System.NullReferenceException that it caused due to trying to access a field of a null object.

16. Modify the program above to use the null propagating operator on the attempt to obtain a substring of s1. Report the output of the program.

```
using System;
class Program
{
    static void Main(string[] args)
    {
        string s1 = null;
        string s2 = s1?.Substring(5, 3);
        Console.WriteLine(s2);
        Console.ReadKey();
    }
}
```

Output: nothing.
The output is as expected, since s1 is null. The benefit of the null propagating operator is that it has helped avoid the exception, and does so without requiring try/catch blocks (to be seen in the chapter on exceptions).

17. What is the result of running the following program?

```
using System;
class Program
{
    static void Main(string[] args)
    {
        string s = null;
        int? int01 = s.length;
        Console.WriteLine("Length={0}.", int01);
    }
}
```

The program stops running, due to the exception System.NullReferenceException that it caused due to trying to access a field of a null object.

18. Using the null propagating operator, assign the length of the string in the preceding exercise to the int? variable int01. What is the resulting output of the program now?

```
using System;
class Program
{
    static void Main(string[] args)
    {
        string s = null;
        int? int01 = s?.Length;
        Console.WriteLine("Length={0}.", int01);
        Console.ReadKey();
    }
}
```

Output: Length=.
This shows that the int? has been assigned a value of null by the null propagating operator.

19. What is the output of this program? Explain why it is so.