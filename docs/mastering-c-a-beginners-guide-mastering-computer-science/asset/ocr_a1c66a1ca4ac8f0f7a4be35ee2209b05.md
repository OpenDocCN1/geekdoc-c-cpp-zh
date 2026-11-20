```
{
    //abstract method with no
    implementation
    public abstract void displayData();
    }
    //derived class
    public class test: Employees
    {
        //abstract class method
        implementation
        public override void displayData()
        {
            Console.WriteLine("Abstract
        class method");
        }
    }
class abstractClass
{
    static void Main(string[] args)
    {
        // class instance
        new test().displayData();
    }
}
}
```

# Sealed Classes

Sealed classes are the opposite of abstract classes. While abstract classes are inherited and are refined in the derived class, sealed classes cannot be inherited. You can create an instance of a sealed class.

Let's say you are a developer of a class library, and some of the classes in the class library are extensible, but other