This would produce an object with FirstName, MiddleName, and LastName properties. If you were to create another object that looked like:

```
var doctor = new { FirstName = "Leonard", MiddleName = "", LastName = "McCoy" };
```

then the types of captain and doctor are the same. You could set captain = doctor, for example.

If the values that are being set come from another object, then the initializer can be abbreviated. If you already have a class that contains the properties FirstName, MiddleName, and LastName and you have an instance of that class with the instance name person, then the captain object could be initialized like this:

```
var captain = new { person.FirstName, person.MiddleName, person.LastName };
```

The property names from the person object would be projected to the new object named captain, so the object named captain would have the FirstName, MiddleName, and LastName properties.

The actual type name of these new objects is unknown. The compiler “makes up” a name for the type, but only the compiler is ever able to make use of it. Therefore, you can’t and shouldn’t plan on using any type reflection on the new objects because you will not get consistent results.

# STRUCTS

So far, you have seen how classes offer a great way to encapsulate objects in your program. You have also seen how they are stored on the heap in a way that gives you much more flexibility in data lifetime, but with a slight cost in performance. This performance cost is small thanks to the optimizations of managed heaps. However, in some situations all you really need is a small data structure. If so, a class provides more functionality than you need, and for best performance you probably want to use a struct. Consider the following example:

```
class Dimensions
{
    public double Length;
    public double Width;
}
```

This code defines a class called Dimensions, which simply stores the length and width of an item. Suppose you’re writing a furniture-arranging program that enables users to experiment with rearranging their furniture on the computer, and you want to store the dimensions of each item of furniture. It might seem as though you’re breaking the rules of good program design by making the fields public, but the point is that you don’t really need all the facilities of a class for this. All you have is two numbers, which you’ll find convenient to treat as a pair rather than individually. There is no need for a lot of methods, or for you to be able to inherit from the class, and you certainly don’t want to have the .NET runtime go to the trouble of bringing in the heap, with all the performance implications, just to store two doubles.

As mentioned earlier in this chapter, the only thing you need to change in the code to define a type as a struct instead of a class is to replace the keyword class with struct:

```
struct Dimensions
{
    public double Length;
    public double Width;
}
```

Defining functions for structs is also exactly the same as defining them for classes. The following code demonstrates a constructor and a property for a struct:

```
struct Dimensions
{
    public double Length;
    public double Width;

    public Dimensions(double length, double width)
```