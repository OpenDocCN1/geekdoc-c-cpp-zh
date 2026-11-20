# Objects

Objects are fundamental building blocks of a C# OOP program. An object is a combination of methods and data. The data and the methods are called members of an object. In an OOP program, we develop objects. These objects communicate together through methods. Each Object can send messages, receive messages, and process data.

For creating an object, there are two steps. First, we define a class. A class is actually a template for an object. It is a design that elaborates the state and behavior that the objects of the class all share. A class can be used to create as many objects. Objects made at runtime from a class are called instances of that particular Class.

For example, a “Car” usually has common elements such as Car color, engine, mileage, etc. In OOP terminology, these would be called a Class Properties or Attributes of a Bike object. Here is an example of an Object:

```
public class Car
{
    //This is the class that include
    all properties and behavior of an object
Car //here are some properties of class
public string color;
public string engine;
public int mileage;
Car //here is some behavior of class
public string GetColor()
```