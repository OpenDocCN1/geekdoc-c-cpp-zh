With the above example we can see that MyCounter lives next to UseMyCounter(), and likewise for MyFloat and UseMyFloat(). Here we see the data and function are grouped together.

```
class DefineVariablesFirst
{
    public int FirstInt;
    public int SecondInt;
    public int ThirdInt;

    public void UseFirstInt()
    {
        Debug.Log(FirstInt);
    }
    public void UseSecondInt()
    {
        Debug.Log(SecondInt);
    }
    public void UseThirdInt()
    {
        Debug.Log(ThirdInt);
    }
}
```

C# allows for functions and variables to appear in any order within the class definition. C# ignores how the different members are arranged. This doesn't always hold true, especially once we get into how code itself is executed, but at the class level, or at the class scope, as programmers like to say, the ordering isn't as important.

Not all programming languages will allow this. UnrealScript, for example, enforces all variables live at the beginning of a function. Declaring them anywhere else raises an error. C# understands that formatting is less important than clarity. Declaring variables close to where they are used, however, is important for readability.

# 4.4.5 Class Members

As we add functions and variables to a class, we're adding members to the class. In the previous example, num is a member of MyClass. So too are PrintNum() and any other functions or variables included in the class. We can refer to some of the members as public, which means that other classes can access them, while the inaccessible members are private.

In most cases, if public is not used then you can assume the member belongs to private. Private members cannot be accessed from outside of the class, at least not directly. However, functions on the inside or local to the class can modify them freely.

# 4.4.6 What We've Learned

We just covered some of the very basic concepts of what makes up a class. There are plenty of other keywords and some complex concepts that we have yet to touch on. Later, we'll get into some additional clever tricks that classes allow for.

On your own, you should practice creating different data fields and add more functions to your class to get a feel for how they work. As you learn how to use more keywords, you should add them to your own classes to check that you understand how the keywords work.