The keyword **base** is used under the following circumstances:

+   1. A constructor in a child class can use it to invoke a constructor of choice in its parent class.
+   2. A method in a child class can use it to invoke a method of the same name in its parent class that it the child class has hidden with the keyword **new** or overridden with the keyword **override**.
+   3. Exercises on these will be seen later.

36. What is the problem with the following code?

```
using System;
namespace PracticeYourCSharp
{
public class A
{
public A(int x)
{
return;
// Here we have defined a constructor which is not parameterless for this class.
}
}
public class B:A
{
}
class Program
{
static void Main(string[] args)
{
B obj1 = new B();
}
}
}
```

(Note first that class A has one constructor which takes arguments and that class B only has as constructor the default parameterless constructor)

Stated succinctly, the problem is that there is no constructor in the parent class A for the constructor of its child class B (B has the compiler created default parameterless constructor) to invoke. A detailed explanation of the problem appears below.

It has been stated previously that once a constructor is defined for a class by the programmer, the compiler no longer takes on the responsibility of providing a parameterless constructor for the class in question. Thus, class A in this example does not have a parameterless constructor. This is not wrong, but in this example, it is a part of the problem. We also know that when an object of a given class is created, the constructor of the object will by default seek to invoke the parameterless constructor of its parent class. In the code sample given above, the problem is that there is no parameterless constructor in class A to be invoked when an object of class B is instantiated.

37. What is the solution to the non-compilation of the code in the preceding question?

The most direct solution is to create a parameterless constructor in the parent class.

38. Identify what is wrong with the code below and propose how to fix it.

```
using System;
namespace PracticeYourCSharp
{
public class A
{
public A(int x)
{
return;
}
}
public class B:A
```