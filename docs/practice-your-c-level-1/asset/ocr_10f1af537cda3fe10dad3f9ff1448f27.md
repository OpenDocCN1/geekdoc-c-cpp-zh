```
using System;
class Program
{
    static void Main(string[] args)
    {
        string s = null;
        int int02 = s?.Length ?? 0;
        Console.WriteLine("Length={0} .", int02);
        Console.ReadKey();
    }
}
```

Output: Length=0.
In assigning a value to int02, we have used the null propagating operator and the null-coalescing operator together, with the result in this case being that the value 0 is assigned to the int int02.