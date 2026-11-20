```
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

# 4.4.5 Class Members

As we add functions and variables to a class, we're adding members to the class. In the previous example, num is a member of MyClass. So too are PrintNum() and any other functions or variables included in the class. We can refer to some of the members as public, which means that other classes can access them, while the inaccessible members are private.

In most cases, if public is not used then you can assume the member belongs to private. Private members cannot be accessed from outside of the class, at least not directly. However, functions on the inside or local to the class can modify them freely.

# 4.4.6 What We've Learned

We just covered some of the very basic concepts of what makes up a class. There are plenty of other keywords and some complex concepts for that we have yet to even touch on. Later on, we'll get into some of the more clever tricks that classes allow for.

On your own, you should practice creating different data fields and add more functions to your class to get a feel for how they work. As you learn how to use more keywords, you should add them to your own classes to check that you understand how the keywords work.

Example.cs is a class. In this chapter, we created MyClass as a class inside of the Example class. MyClass is an example of a nested class, or a class inside of a class. You're allowed to write multiple nested classes.