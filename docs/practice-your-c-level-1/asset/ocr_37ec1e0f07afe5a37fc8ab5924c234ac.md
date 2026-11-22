4. What is the difference in behavior between ref and out?

ref requires that the caller initialize the variable in question before it is passed. The called method is free to change (or not) the value of the ref variable. out demands that the variable be assigned a value by the called method before it is sent back. Note: these keywords have previously been explained in Chapter 21. Methods (Introduction).

5. In the program below, we attempt to modify certain variables in a called method named Modify. Predict the output of the program for the attempted modification of each of an int, an int passed by reference using the keyword ref, int[], string, string[] and a StringBuilder.

```
using System;
using System.Text;

namespace PracticeYourCSharp
{
    class Program
    {
        public static void Modify(int z1, ref int z2, int[] a, string str01, string[] sa01,
                                  StringBuilder sb01)
        {
            z1++; z2++;
            str01 = str01 + "Modified!"; // Try to modify the integers
            sb01.Append("Modified!"); // Try to modify the string
            sa01[0] += " Modified!"; // Try to modify the StringBuilder
            if (a.Length < 1) return; // Try to modify the string in the array
            for (int count = 0; count < a.Length; count++)
                a[count]++;
        }

        static void Main(string[] args)
        {
            int z1 = 500; int z2=221;
            int[] a = new int[] { 1, 2, 3, 4, 5 };
            string str01 = "Hello. ";
            string[] sArray01 = new String[] { "String element 0 " };
            StringBuilder sb01 = new StringBuilder("Hello. ");

            Modify(z1, ref z2, a, str01, sArray01, sb01);

            Console.WriteLine("1. Integer : z1={0}, z2={1}", z1, z2);
            Console.WriteLine("2. Int Array : The int array contents are : ");
            for (int count = 0; count < a.Length; count++)
                Console.WriteLine("{0}", a[count]);
            Console.WriteLine("3. String : {0}", str01);
            Console.WriteLine("4. String Array : sArray01[0]={0}", sArray01[0]);
            Console.WriteLine("5. StringBuilder: {0}", sb01);
            Console.ReadKey();
        }
    }
}
```

| Results | Explanation |
|---|---|
| 1. Integer : z1=500, z2=222; | 1. The int z1 will not be modified as passed, because integers are value types. For a value type to be modified you have to pass it by reference (ref or out) as was done for z2. Observe that z2 was modified successfully. |
| 2. Int Array : The int array contents are:
2
3
4
5
6 | 2. An array is a reference type! Therefore when we pass an array to a method, we are passing the address of the array and thus implicitly passing the address of each of its contents. Therefore, even though the array is an array of integers which are a value type, |