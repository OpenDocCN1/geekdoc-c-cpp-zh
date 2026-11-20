value of one handle to another simply copies the address (or `nullptr`) from one to the other so that both objects reference the same object.

The output is produced by the three calls of the `Console::WriteLine()` function. Unfortunately, the output is not the values of the value class objects, but simply the class name. So how did this come about? It was optimistic to expect the values to be produced — after all, how will the compiler know how they should be presented? `Height` objects contain two values — which one should be presented as the value? The class has to have a way to make the value available in this context.

# The ToString() Function in a Class

Every C++/CLI class that you define has a `ToString()` function — I’ll explain how this comes about in Chapter 9 when I discuss class inheritance — that returns a handle to a string that is supposed to represent the class object. The compiler arranges for the `ToString()` function for an object to be called whenever it recognizes that a string representation of an object is required, and you can call it explicitly, if necessary. For example, you could write this:

```
double pi(3.142);
Console::WriteLine(pi.ToString());
```

This outputs the value of pi as a string, and it is the `ToString()` function that is defined in the `System::Double` class that provides the string. Of course, you would get the same output without explicitly calling the `ToString()` function.

The default version of the `ToString()` function that you get in the `Height` class just outputs the class name, because there is no way to know ahead of time what value should be returned as a string for an object of your class type. To get an appropriate value output by the `Console::WriteLine()` function in the previous example, you must add a `ToString()` function to the `Height` class that presents the value of an object in the form that you want.

Here’s how the class looks with a `ToString()` function:

```
// Class representing a height
value class Height
{
private:
  // Records the height in feet and inches
  int feet;
  int inches;
public:
  // Create a height from inches value
  Height(int ins)
  {
    feet = ins/12;
    inches = ins%12;
  }
  // Create a height from feet and inches
```