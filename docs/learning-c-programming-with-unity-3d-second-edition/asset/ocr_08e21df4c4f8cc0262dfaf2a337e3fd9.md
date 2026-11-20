The key difference is that the children can decide what happens based on those behaviors. The data that is collected can be used in any way. A child class inherits the functions of its parent class. When the child’s function is executed, it operates the same way as its parent. It can be more interesting to have the child’s function behave differently from the inherited version of the function.

# ## 6.13.1 Function Overrides

The override keyword following the public keyword in a function declaration tells the child version of the function to clear out the old behavior and implement a new version. We’ve seen how member functions work when they’re used by another class. Now we’re going to see how to effect the operation of inherited functions.

# ## 6.13.1.1 A Basic Example

Revisiting the Parent-Child relation again in the Chapter 6 Unity Project in the InheritanceAgain_Scene. We find the following code to the ParentClass:

```
```csharp
public class ParentClass
{
    public void ParentFunction()
    {
        Debug.Log("Parent Says Hello.");
        FunctionA();
        FunctionB();
    }

    public void FunctionA()
    {
        Debug.Log("Parent Function A Says Hello.");
    }

    public void FunctionB()
    {
        Debug.Log("Parent Function B Says Hello.");
    }
}
```
```

When the ParentFunction() is called in the Start() function of the InheritanceAgain script in the InheritanceAgain_Scene, this will produce the expected “Parent says Hello.” followed by “Parent Function A says Hello.” and then “Parent Function B says Hello.” in the Console panel.

ChildClass is based on ParentClass, and we have an opportunity to make modifications by adding layers of code. To make see this modification, we need to reuse the code from the ParentClass class in the ChildClass. The ParentFunction() is called from the ChildFunction() of the Child class.

```
```csharp
public class ChildClass : ParentClass
{
    public void ChildFunction()
    {
        ParentFunction();
    }
}
```
```