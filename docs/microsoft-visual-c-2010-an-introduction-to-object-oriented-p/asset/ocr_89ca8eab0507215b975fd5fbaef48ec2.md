Properties have **accessors** that specify the statements that execute when a class's fields are accessed. Specifically, properties contain **set accessors** for setting an object's fields and **get accessors** for retrieving the stored values.

> When a property has a set accessor, programmers say the property can be "written to." When it has a get accessor, programmers say the property can be "read from." When a property has only a get accessor (and not a set accessor), it is a **read-only property**.

> C# programmers refer to properties as "smart fields."

> In C#, the get and set accessors are often called the **getter** and the **setter**, respectively.

Figure 9-8 shows an Employee class in which a property named IdNumber has been defined in the shaded area. A property declaration resembles a variable declaration; it contains an access modifier, a data type, and an identifier. It also resembles a method in that it is followed by curly braces that contain statements. By convention, a property identifier is the same as the field it manipulates, except the first letter is capitalized. Following the property identifier, you define accessors between curly braces. The IdNumber property in Figure 9-8 contains both get and set accessors; a property declaration can contain a get accessor, a set accessor, or both.

```
class Employee
{
    private int idNumber;
    public int IdNumber
    {
        get
        {
            return idNumber;
        }
        set
        {
            idNumber = value;
        }
    }
    public void WelcomeMessage()
    {
        Console.WriteLine("Welcome from Employee #{0}", IdNumber);
        Console.WriteLine("How can I help you?");
    }
}
```

# Figure 9-8 Employee class with defined property

> Be careful with capitalization of properties. For example, within a get accessor for IdNumber, if you return IdNumber instead of idNumber, you initiate an infinite loop—the property continuously accesses itself.