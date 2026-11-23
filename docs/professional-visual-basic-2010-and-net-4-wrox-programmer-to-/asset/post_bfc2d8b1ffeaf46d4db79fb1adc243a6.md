
Add a button with the following code (you have to import the System.Reflection namespace for this to work):

```
Private Sub Button1_Click(ByVal sender As System.Object, _
ByVal e As System.EventArgs) Handles Button1.Click
Dim obj As Object
Dim dll As Assembly
dll = Assembly.LoadFrom("...\Objects\bin\Release\Objects.dll")
obj = dll.CreateInstance("Objects.External")
MsgBox(obj.DistanceTo(10, 10))
End Sub
```

There is a lot going on here, so let's walk through it. First, notice that you are reverting to late binding; your obj variable is declared as type Object. You will look at using reflection and multiple interfaces in a moment, but for now you will use late binding.

Next, you have declared a dll variable as type Reflection.Assembly. This variable will contain a reference to the Objects assembly that you will be dynamically loading through your code. Note that you are not adding a reference to this assembly via Project ➤ Add Reference. You will dynamically access the assembly at runtime.

You then load the external assembly dynamically by using the Assembly.LoadFrom method:

```
dll = Assembly.LoadFrom("...\Objects\bin\Release\Objects.dll")
```

This causes the reflection library to load your assembly from a file on disk at the location you specify. Once the assembly is loaded into your process, you can use the dll variable to interact with it, including interrogating it to get a list of the classes it contains or to create instances of those classes.

![](img/855329d412afe94041d9d66af91073f1_237_0.png)

You can then use the CreateInstance method on the assembly itself to create objects based on any class in that assembly. In this case, you are creating an object based on the External class:

```
obj = dll.CreateInstance("Objects.External")
```

Now you have an actual object to work with, so you can use late binding to invoke its DistanceTo method. At this point, your code is really no different from that in the earlier late-binding example, except that the assembly and object were created dynamically at runtime, rather than being referenced directly by your project.

Now you should be able to run the application and have it dynamically invoke the assembly at runtime.

## Polymorphism via Reflection and Multiple Interfaces

You can also use both reflection and multiple interfaces together. You have seen how multiple interfaces enable you to have objects from different classes implement the same interface and thus be treated identically. You have also seen how reflection enables you to load an assembly and class dynamically at runtime.

You can combine these concepts by using an interface shared in common between your main application and your external assembly, using reflection to load that external assembly dynamically at runtime.

First, create the interface that will be shared across both application and assembly. To do so, add a new Class Library project to your solution named “Interfaces” by selecting File ➤ Add ➤ New Project. Once it is created, drag and drop the Interfaces.vb module from your original application into the new project (hold down the Shift key as you move it). This makes the IShared interface part of that project and no longer part of your base application.

Of course, your base application still uses IShared, so you want to reference the Interfaces project from your application to gain access to the interface. Do this by right-clicking your OOExample project in the Solution Explorer window and selecting Add Reference. Then add the reference, as shown in Figure 3-15.

![](img/855329d412afe94041d9d66af91073f1_238_0.png)

Because the IShared interface is now part of a separate assembly, add an Imports statement to Form1, Encapsulation, and Poly so that they are able to locate the IShared interface:

```
Imports Interfaces
Imports Interfaces
Public Class External
Implements IShared
Public Function CalculateDistanceTo(ByVal x As Single, ByVal y As Single) _
As Single
Implements IShared.CalculateDistance
Return x * y
End Function
End Class
```

Code snippet from Interfaces

With both the main application and the external assembly using the same data type, you are ready to implement the polymorphic behavior using reflection.

Remove the Option Strict Off code from Form1. Bring up the code window for Form1 and change the code behind the button to take advantage of the IShared interface:

```
Private Sub btnReflection_Click(ByVal sender As System.Object, _
ByVal e As System.EventArgs) Handles Button1.Click
Dim obj As IShared
Dim dll As String
dll = Assembly.LoadFrom("..\..\..\Objects\bin\Release\Objects.dll")
obj = CType(dll.CreateInstance("Objects.External"), IShared)
ShowDistance(obj)
End Sub
```

Code snippet from Form1

All you have done here is change the code so that you can pass your dynamically created object to the ShowDistance method, which you know requires a parameter of type IShared. Because your class implements the same IShared interface (from Interfaces) used by the main application, this will work perfectly. Rebuild and run the solution to see this in action.

This technique is very nice, as the code in `ShowDistance` is strongly typed, providing all the performance and coding benefits; but both the DLL and the object itself are loaded dynamically, providing a great deal of flexibility to your application.

## Polymorphism with Inheritance

Inheritance, discussed earlier in this chapter, can also be used to enable polymorphism. The idea here is very similar to that of multiple interfaces, as a subclass can always be treated as though it were the data type of the parent class.

> Many people consider the concepts of inheritance and polymorphism to be tightly intertwined. As you have seen, however, it is perfectly possible to use polymorphism without inheritance.

At the moment, both your `Encapsulation` and `Poly` classes are implementing a common interface named `IShared`. You can use polymorphism to interact with objects of either class via that common interface. The same is true if these are child classes based on the same base class through inheritance. To see how this works, in the OOExample project, add a new class named `Parent` by selecting Add ➤ Class and insert the following code:

```
Public MustInherit Class Parent
    Public MustOverride Function DistanceTo(ByVal x As Single, _
        ByVal y As Single) As Single
End Class
```

As described earlier, this is an abstract base class, a class with no implementation of its own. The purpose of an abstract base class is to provide a common base from which other classes can be derived.

To implement polymorphism with inheritance, you do not need to use an abstract base class. Any base class that provides overridable methods (using either the `MustOverride` or `Overridable` keywords) will work fine, as all its subclasses are guaranteed to have that same set of methods as part of their interface, and yet the subclasses can provide custom implementation for those methods.

In this example, you are simply defining the `DistanceTo` method as being a method that must be overridden and implemented by any subclass of `Parent`. Now you can bring up the `Encapsulation` class and change it to be a subclass of `Parent`:

```
Public Class Encapsulation
    Inherits Parent
    Implements IShared
End Class
```

You do not need to stop implementing the `IShared` interface just because you are inheriting from `Parent`; inheritance and multiple interfaces coexist nicely. You do, however, have to override the `DistanceTo` method from the `Parent` class.

The `Encapsulation` class already has a `DistanceTo` method with the proper method signature, so you can simply add the `Overrides` keyword to indicate that this method will override the declaration in the `Parent` class:

```
Public Overrides Function DistanceTo(ByVal x As Single, _
    ByVal y As Single) As Single
    As Single Implements IShared.CalculateDistance
End Function
```

At this point, the `Encapsulation` class not only implements the common `IShared` interface and its own native interface, but also can be treated as though it were of type `Parent`, as it is a subclass of `Parent`. You can do the same thing as the `Poly` class:

```
Public Class Poly
    Inherits Parent
    Implements IShared
    Public Overrides Function DistanceTo( _
End Class
```
