
There are some important rules you must follow when declaring polymorphic methods (as discussed in the following sidebar, “Virtual Methods and Polymorphism”) by using the virtual and override keywords:

- You’re not allowed to declare a private method when using the `virtual` or `override` keyword. If you try, you’ll get a compile-time error. Private really is private.
- The two method signatures must be identical—that is, they must have the same name, number, and type of parameters. In addition, both methods must return the same type.
- The two methods must have the same level of access. For example, if one of the two methods is public, the other must also be public. (Methods can also be protected, as you will find out in the next section.)
- You can override only a virtual method. If the base class method is not virtual and you try to override it, you’ll just get a compile-time error. This is sensible; it should be up to the designer of the base class to decide whether its methods can be overridden.
- If the derived class does not declare the method by using the `override` keyword, it does not override the base class method. In other words, it becomes an implementation of a completely different method that happens to have the same name. As before, this will cause a compile-time hiding warning, which you can silence by using the `new` keyword as previously described.
- An `override` method is implicitly virtual and can itself be overridden in a further derived class. However, you are not allowed to explicitly declare that an override method is virtual by using the `virtual` keyword.

## Virtual Methods and Polymorphism

Virtual methods enable you to call different versions of the same method, based on the type of the object determined dynamically at run time. Consider the following example classes that define a variation on the `Mammal` hierarchy described earlier:

```csharp
class Mammal
{
    ...
    public virtual string GetTypeName()
    {
        return "This is a mammal";
    }
}

class Horse : Mammal
{
    ...
    public override string GetTypeName()
    {
        return "This is a horse";
    }
}

class Whale : Mammal
{
    ...
    public override string GetTypeName()
    {
        return "This is a whale";
    }
}

class Aardvark : Mammal
{
    ...
}
```

Notice two things: first, the override keyword used by the GetTypeName method in the Horse and Whale classes, and second, the fact that the Aardvark class does not have a GetTypeName method.

Now examine the following block of code:

```csharp
Mammal myMammal;
Horse myHorse = new Horse(...);
Whale myWhale = new Whale(...);
Aardvark myAardvark = new Aardvark(...);

myMammal = myHorse;
Console.WriteLine(myMammal.GetTypeName()); // Horse
myMammal = myWhale;
Console.WriteLine(myMammal.GetTypeName()); // Whale
myMammal = myAardvark;
Console.WriteLine(myMammal.GetTypeName()); // Aardvark
```

What will be output by the three different Console.WriteLine statements? At first glance, you would expect them all to print "This is a mammal," because each statement calls the GetTypeName method on the myMammal variable, which is a Mammal. However, in the first case, you can see that myMammal is actually a reference to a Horse. (Remember, you are allowed to assign a Horse to a Mammal variable because the Horse class inherits from the Mammal class.) Because the GetTypeName method is defined as virtual, the runtime works out that it should call the Horse.GetTypeName method, so the statement actually prints the message "This is a horse." The same logic applies to the second Console.WriteLine statement, which outputs the message "This is a whale." The third statement calls Console.WriteLine on an Aardvark object. However, the Aardvark class does not have a GetTypeName method, so the default method in the Mammal class is called, returning the string "This is a mammal."

This phenomenon of the same statement invoking a different method depending on its context is called polymorphism, which literally means "many forms."

## Understanding protected Access

The public and private access keywords create two extremes of accessibility: public fields and methods of a class are accessible to everyone, whereas private fields and methods of a class are accessible to only the class itself.

These two extremes are sufficient when considering classes in isolation. However, as all experienced object-oriented programmers know, isolated classes cannot solve complex problems. Inheritance is a powerful way of connecting classes, and there is clearly a special and close relationship between a derived class and its base class. Frequently, it is useful for a base class to allow derived classes to access some of its members while hiding these same members from classes that are not part of the hierarchy. In this situation, you can use the protected keyword to tag members:

- If class A is derived from another class B, it can access the protected class members of class B. In other words, inside the derived class A, a protected member of class B is effectively public.
- If class A is not derived from another class B, it cannot access any protected members of class B. In other words, within class A, a protected member of class B is effectively private.

C# gives programmers complete freedom to declare methods and fields as protected. However, most object-oriented programming guidelines recommend keeping your fields strictly private. Public fields violate encapsulation because all users of the class have direct, unrestricted access to the fields. Protected fields maintain encapsulation for users of a class, for whom the protected fields are inaccessible. However, protected fields still allow encapsulation to be violated by classes that inherit from the class.

![](img/d9ef2aad03011fc9c19e1bfdac39751d_272_0.png)

> Note You can access a protected base class member not only in a derived class but also in classes derived from the derived class. A protected base class member retains its protected accessibility in a derived class and is accessible to further derived classes.

In the following exercise, you will define a simple class hierarchy for modeling different types of vehicles. You will define a base class named Vehicle and derived classes named Airplane and Car. You will define common methods named StartEngine and StopEngine in the Vehicle class, and you will add some methods to both of the derived classes that are specific to those classes. Last you will add a virtual method named Drive to the Vehicle class and override the default implementation of this method in both of the derived classes.

## Create a hierarchy of classes

- 1. Start Microsoft Visual Studio 2010 if it is not already running.
- 2. Open the Vehicles project, located in the \\Microsoft Press\\Visual CSharp Step By Step\\Chapter 12\\Vehicles folder in your Documents folder.

The Vehicles project contains the file Program.cs, which defines the Program class with the Main and DoWork methods that you have seen in previous exercises.

- 3. In Solution Explorer, right-click the Vehicles project, point to Add, and then click Class.

The Add New Item—Vehicles dialog box appears, enabling you to add a new file defining a class to the project.

- 4. In the Add New Item—Vehicles dialog box, verify that the Class template is highlighted in the middle pane, type Vehicle.cs in the Name box, and then click Add.

The file Vehicle.cs is created and added to the project and appears in the Code and Text Editor window. The file contains the definition of an empty class named Vehicle.

- 5. Add the StartEngine and StopEngine methods to the Vehicle class as shown next in bold:

```csharp
class Vehicle
{
    public void StartEngine(string noiseToMakeWhenStarting)
    {
        Console.WriteLine("Starting engine: {0}", noiseToMakeWhenStarting);
    }

    public void StopEngine(string noiseToMakeWhenStopping)
    {
        Console.WriteLine("Stopping engine: {0}", noiseToMakeWhenStopping);
    }
}
```

All classes that derive from the Vehicle class will inherit these methods. The values for the noiseToMakeWhenStarting and noiseToMakeWhenStopping parameters will be different for each different type of vehicle and will help you to identify which vehicle is being started and stopped later.

- 6. On the Project menu, click Add Class.

The Add New Item—Vehicles dialog box appears again.

- 7. In the Name box, type Airplane.cs and then click Add.

A new file containing a class named Airplane is added to the project and appears in the Code and Text Editor window.

- 8. In the Code and Text Editor window, modify the definition of the Airplane class so that it inherits from the Vehicle class, as shown in bold here:

```csharp
class Airplane : Vehicle
{
}
```
