(they can be steered, stopped, accelerated, and so on) and common attributes (they have a steering wheel, an engine, and so on). People use the word _car_ to mean an object that shares these common behaviors and attributes. As long as everyone agrees on what a word means, this system works well, and you can express complex but precise ideas in a concise form. Without classification, it’s hard to imagine how people could think or communicate at all.

Given that classification is so deeply ingrained in the way we think and communicate, it makes sense to try to write programs by classifying the different concepts inherent in a problem and its solution and then modeling these classes in a programming language. This is exactly what you can do with object-oriented programming languages, including Microsoft Visual C#.

# The purpose of encapsulation

Encapsulation is an important principle when defining classes. The idea is that a program that uses a class should not have to account for how that class actually works internally; the program simply creates an instance of a class and calls the methods of that class. As long as those methods do what they are designed to do, the program doesn’t need to know how they are implemented. For example, when you call the Console.WriteLine method, you don’t want to be bothered with all the intricate details of how the Console class physically arranges for data to be written to the screen. A class might need to maintain all sorts of internal state information to perform its various methods. This additional state information and activity is hidden from the program that’s using the class. Therefore, encapsulation is sometimes referred to as information hiding. Encapsulation actually has two purposes:

+   - To combine methods and data within a class—in other words, to support classification
+   - To control the accessibility of the methods and data—in other words, to control the use of the class

# Defining and using a class

In C#, you use the class keyword to define a new class. The data and methods of the class occur in the body of the class between a pair of braces. Following is a C# class called Circle that contains one method (to calculate the circle’s area) and one piece of data (the circle’s radius):

```
class Circle
{
    int radius;
    double Area()
    {
        return Math.PI * radius * radius;
    }
}
```