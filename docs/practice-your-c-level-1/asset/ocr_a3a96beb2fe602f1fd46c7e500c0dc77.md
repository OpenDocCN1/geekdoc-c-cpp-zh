# Understanding virtual methods vs non-virtual methods

There are a significant number of exercises presented on this important sub-topic; these exercises focus heavily on the usage of the keywords new, virtual and override as well as other related topics.

# Method hiding using the keyword new

76. Predict and explain the output of the program shown below.

```
using System;
namespace PracticeYourCSharp
{
class A
{
public void MyName() { Console.WriteLine("My Name is class A."); }
}
class B:A
{
public new void MyName() { Console.WriteLine("My Name is class B."); }
}
class Program
{
static void Main(string[] args)
{
B bObject01 = new B();
object01.MyName();
Console.ReadKey();
}
}
}
```

Output: My Name is class B.

Explanation: The method MyName in class B hides the inherited method MyName in class A, by virtue of having used the keyword new for MyName in class B.

77. Identify the differences between the program below and the one in the preceding exercise. Predict the output of this program and explain why it is so. Also note and explain the compilation issues that arise when compiling the program.

```
using System;
namespace PracticeYourCSharp
{
class A
{
public void MyName() { Console.WriteLine("My Name is class A."); }
}
class B:A
{
public void MyName() { Console.WriteLine("My Name is class B."); }
}
class Program
{
static void Main(string[] args)
{
B bObject01 = new B();
object01.MyName();
Console.ReadKey();
}
}
}
```

Difference(s): The difference between both programs is that in the program in this question the keyword new is not used in the declaration of method MyName of class B, a method which has the same signature as a method in