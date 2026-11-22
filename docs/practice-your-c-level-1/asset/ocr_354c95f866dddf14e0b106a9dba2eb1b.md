When you have a property, the actual field that the property writes to/reads from is called the backing store. This often is a private field in the object in question.

# 12. What is an automatic/auto-implemented property?

An auto-implemented property is a property for which you the programmer do not perform any logic in your accessors (your getter and setter methods) and so are content to let the compiler implement a private backing store (whose name you don't know and don't care to know) for the property.

# 13. Rewrite the following code using properties for the individual fields age, firstName and lastName:

```
using System;

class Person
{
    private string firstName;
    private string lastName;
    private int age;

    public string getFirstName()
    {
        return (firstName);
    }
    public void setFirstName(string firstName)
    {
        this.firstName = firstName;
    }
    public string getLastName()
    {
        return (lastName);
    }
    public void setLastName(string lastName)
    {
        this.lastName = lastName;
    }
    public int getAge()
    {
        return (age);
    }
    public void setAge(int age)
    {
        if ((age >= 0) && (age < 250))
        {
            this.age = age;
        }
    }
}

class Program
{
    static void Main(string[] args)
    {
        Person p01 = new Person();
        p01.setFirstName("John");
        p01.setLastName("Doe");
        p01.setAge(50);
        Console.Writeline("My name is {0} {1} and I am {2} year(s) old.", p01.getFirstName(),
            p01.getLastName(), p01.getAge());
        Console.ReadKey();
    }
}
```

```
using System;

class Person
{
    private string firstName;
    private string lastName;
    private int age;

    public string FirstName
    {
        get { return (firstName); }
        set { firstName = value; }
    }
    public string LastName
    {
        get { return (lastName); }
        set { lastName = value; }
    }
    public int Age
    {
        get
        return (age);
```