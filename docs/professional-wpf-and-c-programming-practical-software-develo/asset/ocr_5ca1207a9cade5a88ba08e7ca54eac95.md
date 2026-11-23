# 4. Object Model Binding

In the previous chapter, we manually populated Education object to a ListView control through C# code, and Data binding is the process that establishes a connection between the application UI and business logic.

Below is a screenshot of how the binding object into control, it looks like.

![](bbox=[0.14, 0.27, 0.82, 0.48])

In C#, you can use the keyword class to define a class. There are two sections in the class declaration: class name with access modifier is public and constructor is initiate method as follows.

```
Education class – C# Code
public class Education
{
    //Declare CLR readonly properties
    public string Qualification { get; }
    public string Major { get; }
    public string University { get; }
    public string Country { get; }
    public string YearAttended { get; }
    public string Grade { get; }
    //Declare Parameterized Constructor
}
```