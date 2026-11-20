+   Instances of a class type are referred to as objects.

+   The idea of an object containing the data implicit to its definition, together with the functions that operate on that data, is referred to as encapsulation.

When I get into the details of object-oriented programming, it may seem a little complicated in places, but getting back to the basics usually helps to make things clearer, so always keep in mind what objects are really about. They are about writing programs in terms of the objects that are specific to the domain of your problem. All the facilities around classes are there to make this as comprehensive and flexible as possible. Let's get down to the business of understanding classes.

# UNDERSTANDING CLASSES

A class is a specification of a data type that you define. It can contain data elements that can either be variables of the fundamental types or of other user-defined types. The data elements may be single data items, arrays, pointers, arrays of pointers of almost any kind, or objects of other class types, so you have a lot of flexibility. A class typically contains functions that operate on objects of the class type by accessing the data elements that they include. So, a class combines both the definition of the elementary data that makes up an object and the means of manipulating the data that belongs to objects of the class type.

The data and functions within a class are called members of the class. Oddly enough, the members of a class that are data items are called data members and the members that are functions are called function members or member functions. The member functions are also sometimes referred to as methods. I will not use this term in general in this book, but it will turn up in Chapter 18.

When you define a class, you define a blueprint for objects of that type. This doesn't actually define any objects, but it does define what the class name means, that is, what an object of the class type will consist of and what operations can be performed on it. It's much the same as if you wrote a description of the basic type double. This wouldn't be an actual variable of type double, but a definition of how it's made up and what you can do with it. To create a variable of a fundamental type, you use a definition statement. It's exactly the same with a class type.

# Defining a Class

Take a look again at the class example you saw earlier — a class of boxes. The CBox type was defined as:

```
class CBox
{
public:
   double m_Length;    // Length of a box in inches
   double m_Width;     // Width of a box in inches
   double m_Height;    // Height of a box in inches
};
```

The class type name follows the class keyword, and the three data members are defined between the curly braces. The data members are defined for the class using the definition statements that you already know and love, and the whole class definition is terminated with a semicolon. The names of