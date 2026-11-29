The bottom line is that you need to determine where you'll use a control. If you plan to use it only in the new environment, creating a property page is a waste of time. Otherwise, you'll probably want to add one with an eye to removing it later.

# Understanding Type Conversion

The Properties window has some advantages that the previous Visual C++ IDE doesn't provide. One of those advantages is automatic type conversion. The .NET Framework as a whole provides a wealth of type conversion features. The Visual Studio .NET IDE makes use of this feature to create a friendly environment for the developer. For example, if you type a 1 into a property designed to provide a bool, the IDE will often convert the value to True for you (False is 0 in the .NET world).

It's important to understand that the type conversion features also extend to the development world. One of the most common ways to convert any value into something that you can print is to use the ToString() method. This particular method appears as part of almost every object. If you have an int that you want to convert to a string for printing, just use the ToString() method to do it. Unfortunately, while ToString() does exist for every object, it doesn't always do something useful. For example, you might receive a string with the object name or type and nothing more. If you want the ToString() method to do something useful in these situations, you need to override the code for a derived class and provide a different implementation.

Sometimes you need a little more control over the string format. In this case, you can use the String::Format() method. This method provides modifiers you can use to present data, especially numbers, in a particular format. For example, if you typed

```
String::Format( "\n\nCurrency:\t{0:C}", myInt );
```

Visual Studio .NET would convert myInt from an integer to a currency format. Notice the use of the curly braces to contain the variable number and the format you want to use with it. You can convert to a number of other formats as well.

Of course, data conversion isn't just a matter of converting some data into a string. Sometimes you need to convert from a string into a number. The .NET Framework provides several means to perform a conversion of text to another type. The first place to look is the System::Convert namespace. You'll find methods there such as ToInt32(), ToBoolean(), and ToDateTime(). Here's an example of the System::Convert namespace in action.

```
int myInt = System::Convert::ToInt32(myString);
```

You can also use the Int32::Parse() method to convert a string into its numeric counterpart. It turns out that there are other Parse() methods available such as Int16::Parse(). The point is that you have multiple ways to convert one value to another when working with .NET.