```
dynamic x = list[i];
x.WhichClass();
x.PrintRoadType();
x.TollPayRequest();
Console.WriteLine("");
Console.ReadKey();
}
```

Notes: It can be seen that dynamic runtime resolution through the usage of the variable type dynamic has yielded a solution which is greatly reduced in size from the use of non-dynamic resolution. It should be understood that the type assigned to the dynamic variable at each iteration in the loop is the actual type/class of the object in the list/array and therefore the methods that are accessed are those of are that class, whether virtual or not (thus obviating the need for the casts that were done in the earlier solutions).

# 100. Accessing methods in the parent class using the keyword base

What is the output of this program? Explain why.

```
using System;
namespace PracticeYourCSharp
{
    class A
    {
        public void Greeting() { Console.WriteLine("Hello how are you?"); }
    }
    class B : A
    {
        public void Greeting()
        {
            base.Greeting();
            Console.WriteLine("I'll be returning now...");
        }
    }
    class Program
    {
        static void Main(string[] args)
        {
            B object01 = new B();
            object01.Greeting();
            Console.ReadKey();
        }
    }
}
```

Output: Hello how are you? I'll be returning now...

The purpose of this exercise is (1) to show that the “hidden” method Greeting in the parent class can still be invoked by an object of the child class by using the keyword base and (2) to ensure that you know how to access methods in the parent class using the keyword base.

# 101. Accessing overridden methods in the parent class using the keyword base

What is the output of this program? Explain why.

```
using System;
namespace PracticeYourCSharp
{
    class A
    {
        public virtual void Greeting() { Console.WriteLine("Hello how are you?"); }
    }
}
```