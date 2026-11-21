# # Understanding parameter arrays

After completing this chapter, you will be able to:

+   - Write a method that can accept any number of arguments by using the params keyword.
+   - Write a method that can accept any number of arguments of any type by using the params keyword in combination with the object type.
+   - Explain the differences between methods that take parameter arrays and methods that take optional parameters.

Parameter arrays are useful if you want to write methods that can take any number of arguments, possibly of different types, as parameters. If you’re familiar with object-oriented concepts, you might be grinding your teeth in frustration at the previous sentence. After all, the object-oriented approach to solving your problem is to define overloaded methods. However, overloading is not always the most suitable approach. This is especially true if you need to create a method that can take a truly variable number of parameters, each of which might vary in type whenever the method is invoked. This chapter describes how you can use parameter arrays to address situations such as this.

# ## Overloading: a recap

Overloading is the technical term for declaring two or more methods with the same name in the same scope. Overloading a method is very useful when you want to perform the same action on arguments of different types.

The classic example of overloading in Microsoft Visual C# is the Console.WriteLine method. This method is overloaded numerous times so you can pass any primitive type argument. The following code example illustrates some of the ways in which the WriteLine method is defined in the Console class:

```
class Console
{
    public static void WriteLine(Int32 value)
    public static void WriteLine(Double value)
    public static void WriteLine(Decimal value)
    public static void WriteLine(Boolean value)
    public static void WriteLine(String value)
    ...
}
```