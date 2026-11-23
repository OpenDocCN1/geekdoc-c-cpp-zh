# Constructors for Structs

You can define constructors for structs in a similar way as you do for classes.

That said, the default constructor, which initializes all fields to zero values, is always present implicitly, even if you supply other constructors that take parameters. You can’t create custom default constructors for structs.

```
```csharp
public Dimensions(double length, double width)
{
    Length = length;
    Width = width;
}
```
```

Incidentally, you can supply a Close or Dispose method for a struct in the same way you do for a class. The Dispose method is discussed in detail in Chapter 17.

# ref structs

Structs are not always put on the stack. They can also live on the heap. You can assign a struct to an object, which results in creating an object in the heap. Such a behavior can be a problem with some types. With .NET Core 2.1, the Span type allows access to memory on the stack. Copies of the Span type need to be atomic. This can only be guaranteed when the type stays on the stack. Also, the Span type can use managed pointers in its fields. Having such pointers on the heap can crash the application when the garbage collector runs. Thus, it needs to be guaranteed that the type stays on the stack.

With a new C# 7.2 language construct, reference types are stored on the heap and value types are typically stored on the stack but also can be stored on the heap. There’s also a third type available—a value type that can only exist on the stack.

This type is created by applying the ref modifier to a struct as shown in the following code snippet. You can add properties, fields of value, reference types, and methods—just like other structs (code file RefStructSample/ValueTypeOnly.cs):

```
```csharp
ref struct ValueTypeOnly
{
    //...
}
```
```

What can’t be done with this type is to assign it to an object—for example, invoke methods of the Object base class such as ToString. This would incur boxing and create a reference type, which is not allowed with this type.

> **NOTE** With most applications you’ll not have a need to create a custom ref struct type. However, for high-performance applications where garbage collection needs to be reduced, there’s need for this type. To get more information about ref struct and the reason for this type, along with ref return and ref locals, you should read Chapter 17 with details about the Span type and more information about ref.

# PASSING PARAMETERS BY VALUE AND BY REFERENCE

Let’s assume you have a type named A with a property of type int named X. The method ChangeA receives a parameter of type A and changes the value of X to 2 (code file PassingByValueAndReference/Program.cs):

```
```csharp
public static void ChangeA(A a)
{
    a.X = 2;
}
```
```