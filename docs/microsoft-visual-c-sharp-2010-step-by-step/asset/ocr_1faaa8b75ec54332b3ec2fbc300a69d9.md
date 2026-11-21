# Using Optional Parameters and Named Arguments

You have seen that by defining overloaded methods you can implement different versions of a method that take different parameters. When you build an application that uses overloaded methods, the compiler determines which specific instances of each method it should use to satisfy each method call. This is a common feature of many object-oriented languages, not just C#.

However, there are other languages and technologies that developers can use for building Windows applications and components that do not follow these rules. A key feature of C# and other languages designed for the .NET Framework is the ability to interoperate with applications and components written by using other technologies. One of the principal technologies used by Microsoft Windows is the Component Object Model, or COM. COM does not support overloaded methods, but instead uses methods that can take optional parameters. To make it easier to incorporate COM libraries and components into a C# solution, C# also supports optional parameters.

Optional parameters are also useful in other situations. They provide a compact and simple solution when it is not possible to use overloading because the types of the parameters do not vary sufficiently to enable the compiler to distinguish between implementations. For example, consider the following method:

```
```csharp
public void DoWorkWithData(int intData, float floatData, int moreIntData)
{
    ...
}
```
```

The DoWorkWithData method takes three parameters: two ints and a float. Now suppose you wanted to provide an implementation of DoWorkWithData that took only two parameters: intData and floatData. You can overload the method like this:

```
```csharp
public void DoWorkWithData(int intData, float floatData)
{
    ...
}
```
```

If you write a statement that calls the DoWorkWithData method, you can provide either two or three parameters of the appropriate types, and the compiler uses the type information to determine which overload to call:

```
```csharp
int arg1 = 99;
float arg2 = 100.0F;
int arg3 = 101;

DoWorkWithData(arg1, arg2, arg3); // Call overload with three parameters
DoWorkWithData(arg1, arg2); // Call overload with two parameters
```
```