

| No. | Question | Answer |
|---|---|---|
| 7. | What are the different ways in which you can pass variables to a method? | You can pass variables to a method in one of the following two ways:<br>1. By value<br>2. By reference |
| 8. | What does the term passing by value mean? | It means merely passing the value of the variable at hand to the called method.<br>For example, if I have a variable x which has a value of 27 and I pass the variable by value to a method, it means I simply passed the value 27 to the method. The method that I am passing the value to doesn't know anything about x itself, just the value of what x contains. |
| 9. | What does the term passing by reference mean? | It means passing the actual variable to the called method. Continuing with the example of x=27 above, if I pass the variable x by reference, it means I actually pass x itself to the called method, rather than just passing the value 27 to the method.<br>The main feature of passing by reference is that when I pass by reference, the called method can modify the value in the variable I passed to it; whereas in calling by value, in a sense I didn't pass any variable to it, I only passed a value, so there really is no variable to modify. |
| 10. | What are the three ways a method can directly return values to its caller? | 1. By the return type indicated in the method declaration<br>2. By using a ref parameter, which is a type of passing by reference<br>3. By using an out parameter, which also is a way of passing by reference |
| 11. | What is the difference between a ref parameter and the out parameter? | ref requires that the calling method initialize the variable in question before it is passed. The called method is free to change the ref parameter that is passed to it.<br>out mandates that the variable be assigned a value by the called method before it is sent back. |
| 12. | Why would you prefer to use call by reference over receiving the returned value via the method declaration? | One reason for this preference is that calling by reference ensures that the variable that is passed by reference is directly modified, rather than the called method returning a value that the calling method then has to assign to a variable.<br>Another reason for passing by reference is that only one value can be passed back directly via the return parameter of a method (unless the returned variable is a data structure of some sort, which has to be explicitly defined (either a class, a structure or tuple), whereas when you pass variables by reference to a method, there is no limit to the number of variables in the method declaration that can be modified by the called method. |
| 13. | Write a static method named addIntegers with a return type of void that adds two integers and returns the resulting integer value in a third integer parameter to the calling method via a ref parameter.<br>To test the method, pass two integer values of choice from Main to addIntegers and have Main print out the result. | using System;<br>namespace PracticeYourCSharp<br>{<br>    class Program<br>    {<br>        static void addIntegers(int a, int b, ref int c)<br>        {<br>            c = a + b;<br>        }<br>        static void Main(string[] args)<br>        {<br>            int total = 0; // Because we are passing using ref,<br>            // we have to initialize this first<br>            addIntegers(5, 2, ref total);<br>            Console.WriteLine(total);<br>            Console.ReadKey();<br>        }<br>    } |
| 14. | Rewrite the preceding exercise, returning the resulting integer via an out parameter. | Modify the code above as follows:<br>static void addIntegers(int a, int b, out int c)<br>{<br>    c = a + b;<br>}<br>static void Main(string[] args)<br>{<br>    int total;<br>    addIntegers(5, 2, out total);<br>    Console.WriteLine(total);<br>    Console.ReadKey();<br>} |

- 15. Write a static method named subs that returns the 2nd and 4th substrings of a given string. Test it from Main, with the string "Mary had a little lamb, little lamb".

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void subs(string inputStr, out string a, out string b)
        {
            a = String.Empty; // initialize this out parameter
            b = String.Empty; // as above
            string[] inputArray = inputStr.Split(' ');
            if(inputStr.Length<=1) a = inputArray[1];
            if(inputStr.Length>3) b = inputArray[3];
        }
        static void Main(string[] args)
        {
            string str1 = "Mary had a little lamb, little lamb";
            string str2, str3;
            subs(str1, out str2, out str3);
            Console.WriteLine("2nd str={0}",str2);
            Console.WriteLine("4th str={0}",str3);
            Console.ReadKey();
        }
    }
}
```

## Parameter arrays

- 16. What is a parameter array?
A parameter array is a mechanism with which to pass a variable number of arguments of a given type to a method. For example, a method used to calculate and return the sum of a variable number of integers passed to it can receive the set of integers in question as a parameter array. Thus, any method calling this one can put any number of integers in the parameter list that they send to this method. The called method would simply note the number of items in the parameter array and add them up using a loop. A parameter array must be the last parameter in the method declaration. Also, there can only be one parameter array in a method declaration.

- 17. Write a static method, that can add any number of integers passed to it in a parameter array and returns this long as the result. Call this method from Main, testing it with the following sets of data:
1. 1, 2, 3, 4, 5, 6, 7, 8, 9, 10
2. 55, 76, 88, 13
3. 3, 7
4. An integer array containing the values 1, 5, 15, 19

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static long addIntegers(params int[] intArray)
        {
            if (intArray.Length == 0) return (0);
            long total = 0;
            for (int i = 0; i < intArray.Length; i++)
                total += intArray[i];
            return (total);
        }
    }
}
```

```csharp
static void Main(string[] args)
{
    long result1 = 0, result2 = 0, result3 = 0, result4 = 0;
    result1 = addIntegers(1, 2, 3, 4, 5, 6, 7, 8, 9, 10);
    result2 = addIntegers(55, 76, 88, 13);
    result3 = addIntegers(3, 7);
    int[] intArray01 = { 1, 5, 15, 19 };
    result4 = addIntegers(intArray01);
    Console.ReadKey();
}
```

- 18. Using the String.Concat method which takes a parameter list, concatenate the elements of the following array:

```csharp
string[] sArray01 = new string[]{"A", "B", "C", "D", "E", "F"};
```

```csharp
using System;
namespace PracticeYourCSharp
{
    class Program
    {
        static void Main(string[] args)
        {
            string[] sArray01 = new string[] { "A", "B", "C", "D", "E", "F" };
            string s1 = String.Concat(sArray01);
            Console.WriteLine(s1);
            Console.ReadKey();
        }
    }
}
```

## Named Arguments

- 19. The 1st of Newton's Laws of Motion states: velocityFinal=velocityInitial + acceleration x time; Write a static method which computes this. The declaration of the method is shown below.

```csharp
public static float velocityF(float velocityI, float time, float acceleration)
```

Call it from Main, with values velocityI=100, time=25, acceleration=10, in the following ways:
1. Simply passing the arguments to the method
2. Naming the arguments and passing them to the method
3. Reverse the order of the named arguments and call the method again

Verify that the results are the same in all three cases.

```csharp
using System;
```

```csharp
namespace PracticeYourCSharp
{
    class Program
    {
        public static float velocityF(float velocityI, float time, float acceleration)
        {
            return (velocityI + (acceleration * time));
        }

        static void Main(string[] args)
        {
            float velocity;
            velocity = velocityF(100, 10, 25);
            Console.WriteLine("The velocity={0}", velocity);
            velocity = velocityF(velocityI: 100, acceleration: 25, time: 10);
            Console.WriteLine("The velocity={0}", velocity);
            velocity = velocityF(time: 10, acceleration: 25, velocityI: 100);
            Console.WriteLine("The velocity={0}", velocity);
        }
    }
}
```

