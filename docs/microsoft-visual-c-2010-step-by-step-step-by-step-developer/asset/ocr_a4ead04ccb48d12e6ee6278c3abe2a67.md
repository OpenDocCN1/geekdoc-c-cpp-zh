In this chapter, you learned about some important differences between value types that hold their value directly on the stack and reference types that refer indirectly to their objects on the heap. You also learned how to use the `ref` and `out` keywords on method parameters to gain access to the arguments. You saw how assigning a value (such as the `int` 42) to a variable of the `System.Object` class creates a boxed copy of the value on the heap and then causes the `System.Object` variable to refer to this boxed copy. You also saw how assigning a variable of a value type (such as an `int`) to a variable of the `System.Object` class copies (or unboxes) the value in the `System.Object` class to the memory used by the `int`.

+   - If you want to continue to the next chapter
+     Keep Visual Studio 2010 running, and turn to Chapter 9.
+   - If you want to exit Visual Studio 2010 now
+     On the File menu, Click Exit. If you see a Save dialog box, click Yes and save the project.

# # Chapter 8 Quick Reference

| To | Do this |
|---|---|
| Copy a value type variable | Simply make the copy. Because the variable is a value type, you will have two copies of the same value. For example:
```
int i = 42;
int copy1 = i;
``` |
| Copy a reference type variable | Simply make the copy. Because the variable is a reference type, you will have two references to the same object. For example:
```
Circle c = new Circle(42);
Circle refc = c;
``` |
| Declare a variable that can hold a value type or the `null` value | Declare the variable using the `?` modifier with the type. For example:
```
int? i = null;
``` |
| Pass an argument to a `ref` parameter | Prefix the argument with the `ref` keyword. This makes the parameter an alias for the actual argument rather than a copy of the argument. The method may change the value of the parameter, and this change is made to the actual argument rather than a local copy. For example:
```
static void Main()
{
    int arg = 42;
    DoWork(ref arg);
    Console.WriteLine(arg);
}
``` |