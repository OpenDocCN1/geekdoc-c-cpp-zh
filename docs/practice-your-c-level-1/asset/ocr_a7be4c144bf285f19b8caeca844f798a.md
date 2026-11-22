```
class Program
{
    static void Main(string[] args)
    {
        int x = 64; // The Number to convert
        int baseA = 2, baseB = 8, baseC = 16;
        string result;
        baseA = 2;
        result = Convert.ToString(x, baseA);
        Console.WriteLine("{0} in numberBase {1} = {2}", x, baseA, result);
        baseB = 8;
        result = Convert.ToString(x, baseB);
        Console.WriteLine("{0} in numberBase {1} = {2}", x, baseB, result);
        baseC = 16;
        result = Convert.ToString(x, baseC);
        Console.WriteLine("{0} in numberBase {1} = {2}", x, baseC, result);
        Console.ReadKey();
    }
}
```

# logical & bitwise operators

| 170. Write a program to output the logical AND of the values 5 and 2. | using System; namespace PracticeYourCsharp { class Program { static void Main(string[] args) { uint a = 5; uint b = 2; uint result; result = a & b; Console.WriteLine("Logical AND of {0},{1} = {2}", a, b, result); Console.ReadKey(); } } } |
| 171. Write a program to output the logical OR of the values 5 and 3. | using System; namespace PracticeYourCsharp { class Program { static void Main(string[] args) { uint a = 5; uint b = 3; uint result; result = a | b; Console.WriteLine("Logical OR of {0},{1} = {2}", a, b, result); Console.ReadKey(); } } } |
| 172. Write a program to output the logical XOR of the values 5 and 3. | using System; namespace PracticeYourCsharp { { |