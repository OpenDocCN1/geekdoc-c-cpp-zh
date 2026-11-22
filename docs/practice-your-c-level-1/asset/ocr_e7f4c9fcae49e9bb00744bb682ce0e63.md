```
Console.ReadKey();
} }
```

# Output

wMethod:My name is class B...I am overriding the method in A
1

# Explanation

We note that we accessed an object of class C with a variable of one of its ancestor classes, A, which is not its immediate ancestor class.

The reason for the 1st line of output is as follows: The virtual method MyName was overridden in class B, but merely hidden in class C via use of the keyword new. As previously stated, whenever a virtual method is invoked (it is defined as virtual in class A, which is the class of the variable being used to access the object), the compiler looks at the actual type of the object in hand (which is an object of class C) and looks for the last override (overridden, not hidden by new) version in the inheritance hierarchy of the method in question (the last ancestor to override that method was its ancestor class B) and applies it to the object at hand.

The reason for the 2nd line of output is as follows: we accessed a non-virtual method. As noted earlier, when a non-virtual method is accessed, C# only looks at the type of the variable in question (therefore it looks at the fact that the variable obj1 is of type class A) to determine which method is the appropriate method; this is method ClassNumber of class A.

# 84. Modify Main from the preceding exercise as shown below and predict and explain its output.

```
static void Main(string[] args)
{
 B obj1 = new C();

 obj1.MyName();
 obj1.ClassNumber();
 Console.ReadKey();
}
```

# Output

wMethod:My name is class B...I am overriding the method in A
2

# Explanation

We note that we accessed an object of class C with a variable of one of its ancestor classes, B, in this case.

The reason for the 1st line of output is the same as the reason for the output of the first line in the solution to the preceding exercise.

The reason for the 2nd line of output is as follows: we accessed a non-virtual method. As noted earlier, when a non-virtual method is accessed, C# only looks at the type of the variable with which the method is being accessed (so it looks at the fact that obj1 is of type class B) to determine which is the appropriate method; this corresponded to method ClassNumber in class B.

# 85. What is the output of this program? Explain why.

```
using System;
namespace PracticeYourCSharp
{
 class A
 {
 public virtual void MyName() { Console.WriteLine("My Name is class A."); }
 }
 class B : A
 {
 public void MyName() { Console.WriteLine("My Name is class B."); }
 //Note, that we didn't use the keyword override
 }
 class Program
```