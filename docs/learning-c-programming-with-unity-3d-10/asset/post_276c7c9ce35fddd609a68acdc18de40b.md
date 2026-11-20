

```
void Start ()
{
    VeryVeryFirstClass FirstClass = new VeryVeryFirstClass ();
    FirstClass.
}
```

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_118_0.png)

If we try to find the num data field when using MonoDevelop we won't see the num data field in the list of members. To make the int num accessible we need the public keyword. The public keyword is similar to several other keywords that change the accessibility of a variable within a class; such keywords are called access modifiers. There are several access modifiers we'll come to use, but for now we'll just get familiar with the public access modifier.

```
class VeryVeryFirstClass
{
    public int num;
}
```

```
void Start ()
{
    VeryVeryFirstClass FirstClass = new VeryVeryFirstClass ();
    FirstClass.
}
```

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_118_1.png)

Adding the keyword public before the int num changes the accessibility to the classes outside of MyClass and allow for other objects to see the data field. The data fields that can be changed this way are called instance variables that are unique to each instance of the class.

An instance is a unique version, or object, based on the class from which it was created from. Each instance stands on its own as a new object created from the class it's based on. All of the class members are unique to each instance. There are systems that circumvent this behavior, but we'll get to that in Section 5.5.

To observe this point, we'll create a few instances of the class and set the data fields to different values.

```
class VeryVeryFirstClass {
    public int num;
}
// Use this for initialization
void Start () {
    VeryVeryFirstClass FirstClass = new VeryVeryFirstClass ();
    FirstClass.num = 1;
    VeryVeryFirstClass SecondClass = new VeryVeryFirstClass ();
    SecondClass.num = 2;
    VeryVeryFirstClass ThirdClass = new VeryVeryFirstClass ();
    ThirdClass.num = 3;
}
```

Here, we created three instances of VeryVeryFirstClass. Each one has its own num data field and each one can be assigned a unique value. To check this, we could go through a process and print out each one.

```
Debug.Log (FirstClass.num);
Debug.Log (SecondClass.num);
Debug.Log (ThirdClass.num);
```

We could add in these three lines after ThirdClass.num was assigned. We could do something a bit more clever by adding a function into the class that does this for us. A class member can be something other than a variable. Functions can also be class members accessible through the dot operator.

```
class VeryVeryFirstClass
{
    public int num;
    public void PrintNum()
    {
        Debug.Log(num);
    }
}
```

Start off by adding a public void PrintNum(), and then add in Debug.Log(num); to the function, following the example above. We'll get a better look at what function really is in Chapter 5, but this example serves as a quick and dirty introduction come back to a simple function nonetheless. Next, we can use the function member by using the same dot operator.

```
void Start()
{
    MyClass FirstClass = new MyClass();
    FirstClass.num = 1;
    MyClass SecondClass = new MyClass();
    SecondClass.num = 2;
    MyClass ThirdClass = new MyClass();
    ThirdClass.num = 3;
    FirstClass.PrintNum();
    SecondClass.PrintNum();
    ThirdClass.PrintNum();
}
```

The PrintNum() function is now usable through the dot operator for each instance of MyClass. There are many nuances that were skipped over, but we'll go into much greater detail in the rest of this book.

### 4.4.4 Class Scope

Data fields can appear anywhere in your class, though a proper system requires that we keep them together at the beginning of a class. However, it's sometimes simple to organize data with functions that need to use them.

```
class VeryVeryFirstClass
{
    public int num;
    public void PrintNum()
    {
        Debug.Log(num);
    }
}
//some other class data field.
public int OtherNum;
public void PrintOtherNum()
{
    Debug.Log(OtherNum);
}
}
```

With the above example we can see that OtherNum isn't grouped with num, but rather its declaration is written just before the function that prints it. Where and when class data fields are declared have no effect on whether or not a function can see it. As a matter of fact, the placement of the declaration statements can happen at the bottom of the class, as seen here:

```
class MyClass
{
    public void PrintNum()
    {
        Debug.Log(num);
    }
    public void PrintOtherNum()
    {
        Debug.Log(OtherNum);
    }
    //declared at the end.
    public int OtherNum;
    public int num;
}
```

The functions and data members of a class can appear in any order. This feature might seem contrary to intuition. However, the C# code is fully compliant and functions just fine, ignoring how the different members are arranged. This rule doesn't always hold true, especially once we get into how code itself is executed, but at the class level, or at the class scope, as programmers like to say, the ordering isn't as important.

Not all programming languages will allow this. UnrealScript, for example, enforces all variables live at the beginning of a function. Declaring them anywhere else raises an error. C# understands that formatting is less important than clarity. Declaring variables close to where they are used, however, is important for readability.

### 4.4.5 Class Members

As we add functions and variables to a class, we're adding members to the class. In the previous example, num is a member of MyClass. So too are PrintNum() and any other functions or variables included in the class. We can refer to some of the members as public, which means that other classes can access them, while the inaccessible members are private.

In most cases, if public is not used then you can assume the member belongs to private. Private members cannot be accessed from outside of the class, at least not directly. However, functions on the inside or local to the class can modify them freely.

### 4.4.6 What We've Learned

We just covered some of the very basic concepts of what makes up a class. There are plenty of other keywords and some complex concepts for that we have yet to even touch on. Later on, we'll get into some of the more clever tricks that classes allow for.

On your own, you should practice creating different data fields and add more functions to your class to get a feel for how they work. As you learn how to use more keywords, you should add them to your own classes to check that you understand how the keywords work.

Example.cs is a class. In this chapter, we created MyClass as a class inside of the Example class. MyClass is an example of a nested class, or a class inside of a class. You're allowed to write multiple nested classes.

```
using UnityEngine;
using System.Collections;
public class Example : MonoBehaviour
{
    class VeryVeryFirstClass
    {
        public int num = 0;
        public void PrintNum()
        {
            Debug.Log(num);
        }
    }
    class AnotherClass
    {
        public int anotherNum = 1;
        public void PrintNum()
        {
            Debug.Log(anotherNum);
        }
    }
    //Use this for initialization
    void Start ()
    {

    }
    //Update is called once per frame
    void Update ()
    {

    }
}
```

We can add as many classes as necessary to any other class. Nested classes can have more classes inside of them.

```
class AnotherClass
{
    public class InsideAgain
    {
        public int insideNum = 0;
        public void PrintInside()
        {
            Debug.Log(insideNum);
        }
    }
    public int anotherNum = 0;
    public void PrintNum()
    {
        Debug.Log(anotherNum);
    }
}
```

We can add class InsideAgain to AnotherClass if we needed to. So long as the classes are all public we're allowed to use them from outside of the class.

```
void Start ()
{
    AnotherClass.InsideAgain ACIA = new AnotherClass.InsideAgain();
    ACIA.insideNum = 10;
    ACIA.PrintInside();
}
```

Using the dot operator from AnotherClass we can get to the classes inside of it. This sort of class-in-a-class layout isn't too common, but there's nothing keeping you from doing it. It's important to remember to keep things as simple as possible. With every layer of obscurity, you add a layer of complexity.

The dot operator allows us to access the contents of a class, including classes within classes. The behavior is used throughout C#, and all of the features rely on classes and class members. We'll see how to access the many functions available to us in Chapter 5.

We've been working in a nested class all this time. To show how this works in another class, we can go back to Unity 3D and create a new class next to Example.cs called AnotherExample.cs. If we open Unity.cs we have access to the AnotherExample class.

```
using UnityEngine;
using System.Collections;
public class AnotherExample : MonoBehaviour {
// Use this for initialization
void Start () {
}
// Update is called once per frame
void Update () {
}
}
```

The above class is the automatically generated class from Unity 3D. This means that in the Example.cs Start () function we're allowed to use the class as though it were any other publically available class. This does mean that there's a completely new C# file alongside the original Example.cs file we have been working in.

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_122_0.png)

When we write code in the Example.cs class the AnotherExample class can be accessed from within the Example class.

