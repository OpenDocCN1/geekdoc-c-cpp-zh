Called when an object is declared

For example, a program that uses the class StringVar defined in Display 11.11 might contain the following:

```
```cpp
StringVar Line(20), motto("Constructors can help.");
cout << "Enter a string of length 20 or less:\n";
Line.input_line(cin);
StringVar temp(Line); //Initialized by the copy constructor.
```
```

The constructor used to initialize each of the three objects of type StringVar is determined by the type of the argument given in parentheses after the object's name. The object Line is initialized with the constructor that has a parameter of type int; the object motto is initialized by the constructor that has a parameter of type const char []. Similarly, the object temp is initialized by the constructor that has one argument of type const StringVar&. When used in this way, a copy constructor is being used just like any other constructor.

A copy constructor should be defined so that the object being initialized becomes a complete, independent copy of its argument. So, in the declaration

```
```cpp
StringVar temp(Line);
```
```

The member variable temp.value is not simply set to the same value as line.value; that would produce two pointers pointing to the same dynamic array. The definition of the copy constructor is shown in Display 11.12. Note that in the definition of the copy constructor, a new dynamic array is created and the contents of one dynamic array are copied to the other dynamic array. Thus, in the previous declaration, temp is initialized so that its string value is equal to the string value of line, but temp has a separate dynamic array. Thus, any change that is made to temp has no effect on line.

As you have seen, a copy constructor can be used just like any other constructor. A copy constructor is also called automatically in certain other situations. Roughly speaking, whenever C++ needs to make a copy of an object, it automatically calls the copy constructor. In particular, the copy constructor is called automatically in three circumstances: (1) when a class object is declared and is initialized by another object of the same type, (2) when a function returns a value of the class type, and (3) whenever an argument of the class type is "plugged in" for a call-by-value parameter. In this case, the copy constructor defines what is meant by "plugging in."

Call-by-value parameters

Why a copy constructor is needed

To see why you need a copy constructor, let's see what would happen if we did not define a copy constructor for the class StringVar. Suppose we did not include the copy constructor in the definition of the class StringVar and suppose we used a call-by-value parameter in a function definition, for example:

```
```cpp
void show_string(StringVar the_string)
{
    cout << "The string is: "
         << the_string << endl;
}
```
```