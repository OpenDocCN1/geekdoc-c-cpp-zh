
Single after the math operation actually occurs is not accurate in relation to what is computed using the Long value. Therefore, both the Single and Double types have limitations in accuracy when you are doing math operations. These accuracy issues result from storage limitations and how binary numbers represent decimal numbers. To better address these issues for large numbers, .NET provides the Decimal type.

## Double

The behavior of the previous example changes if you replace the value type of Single with Double. A Double uses eight bytes to store values, and as a result has greater precision and range. The range for a Double is from 4.94065645841247E-324 to 1.79769313486232E308 for positive values and from -1.79769313486231E308 to -4.94065645841247E-324 for negative values. The precision has increased such that a number that can contain 15 digits before the rounding begins. This greater level of precision makes the Double value type a much more reliable variable for use in math operations. It's possible to represent most operations with complete accuracy with this value. To test this, change the sample code from the previous section so that instead of declaring the variable s as a Single you declare it as a Double and return the code. Don't forget to change the conversion line from ToSingle to ToDouble. The resulting code is shown here. Sub called PrecisionDouble():

```vb
Private Sub PrecisionDouble()
    Dim S As Long = Long.MaxValue
    Dim s As Double = Convert.ToDouble(1)
    TextBox1.Text = 1 & Environment.NewLine
    TextBox1.Text &= s & Environment.NewLine
    s = Convert.ToDouble(s)
    S = Convert.ToInt64(s)
    TextBox1.Text &= 1 & Environment.NewLine
    TextBox1.Text &= Long.MaxValue - 1
End Sub
```

### Code snippet from Form1

The results shown in Figure 2-6 look very similar to those from Single precision except they almost look correct. The result as you can see is off by just 1. On the other hand, this method closes by demonstrating how a 64-bit value can be modified by just one and the results are accurate. The problem isn't specific to .NET; it can be replicated in all major development languages. Whenever you choose to represent very large or very small numbers by eliminating the precision of the least significant digits, you have lost that precision. To resolve this, .NET introduced the Decimal, which avoids this issue.

![](img/855329d412afe94041d9d66af91073f1_127_0.png)

### FIGURE 2-6

## Decimal

The Decimal type is a hybrid that consists of a 12-byte integer value combined with two additional 16-bit values that control the location of the decimal point and the sign of the overall value. A Decimal value consumes 16 bytes in total and can store a maximum value of 79228162514264337593543950335. This value can then be manipulated by adjusting where the decimal place is located. For example, the maximum value while accounting for four decimal places is 7922816251426433759354395.0335. This is because a Decimal isn't stored as a traditional number, but as a 12-byte integer value, with the location of the decimal in relation to the available 28 digits. This means that a decimal does not inherently round numbers the way a Double does.

As a result of the way values are stored, the closest precision to zero that a Decimal supports is 0.0000000000000000000000000001. The location of the decimal point is stored separately; and the decimal type stores a value that indicates whether its value is positive or negative separately from the actual value. This means that the positive and negative ranges are exactly the same, regardless of the number of decimal places.

Thus, the system makes a trade-off whereby the need to store a larger number of decimal places reduces the maximum value that can be kept at that level of precision. This trade-off makes a lot of sense. After all, it's not often that you need to store a number with 15 digits on both sides of the decimal point, and for those cases you can create a custom class that manages the logic and leverages one or more decimal values as its properties. You'll find that if you again modify and rerun the sample code you've been using in the last couple of sections that converts to and from Long values by using Decimals for the interim value and conversion, now your results are completely accurate.

## Char and Byte

The default character set under Visual Basic is Unicode. Therefore, when a variable is declared as type Char, Visual Basic creates a two-byte value, since, by default, all characters in the Unicode character set require two bytes. Visual Basic supports the declaration of a character value in three ways. Placing a c following a literal string informs the compiler that the value should be treated as a character, or the Chr and ChrW methods can be used. The following code snippet shows that all three of these options work similarly, with the difference between the Chr and ChrW methods being the range of available valid input values. The ChrW method allows for a broader range of values based on wide character input values.

```vb
Dim chrLtrA As Char = "a"c
Dim chrAscA As Char = Chr(97)
Dim chrAscB As Char = ChrW(98)
```

To convert characters into a string suitable for an ASCII interface, the runtime library needs to validate each character's value to ensure that it is within a valid range. This could have a performance impact for certain serial operations. Fortunately, Visual Basic supports the byte value type. This type contains a value between 0 and 255, exactly matching the range of the ASCII character set. When interfacing with a system that uses ASCII, it is hence more byte efficient to convert characters to bytes rather than using a Unicode-to-ASCII conversion for a byte array, so the interface between the systems operates significantly faster.

In Visual Basic, the byte value type expects a numeric value. Thus, to assign the letter "a" to a Byte, you must use the appropriate character code. One option to get the numeric value of a letter is to use the Asc method, as shown here:

```vb
Dim bytLtrA As Byte = Asc("a")
```

## DateTime

The Visual Basic Date keyword has always supported a structure of both date and time. You can, in fact, declare date values using both the DateTime and Date types. Note that internally Visual Basic no longer stores a date value as a Double; however, it provides key methods for converting the current internal date representation to the legacy Double type. The ToOADate and FromOADate methods support backward compatibility during migration from previous versions of Visual Basic.

Visual Basic also provides a set of shared methods that provides some common dates. The concept of shared methods is described in more detail in the next chapter, which covers object class syntax, but, in short, shared methods are available even when you don't create an instance of a class. For the DateTime structure, the Now method returns a Date value with the local date and time. This method has not been changed from Visual Basic 6.0, but the Today and UtcNow methods have been added. These methods can be used to initialize a Date object with the current local date, or the date and time based on Universal Coordinated Time (also known as Greenwich Mean Time), respectively. You can use these shared methods to initialize your classes, as shown in the following code sample:

```vb
Private Sub Dates()
    Dim dblNow As Double
    Dim dtToday As DateTime
    TextBox1.Text = dblNow & Environment.NewLine
    TextBox1.Text &= dtToday.ToShortDateString & Environment.NewLine
    TextBox1.Text = DateTime.UtcNow() & Environment.NewLine
    Dim dtsString = #12/13/2009#
    TextBox1.Text &= dtsString.ToLongDateString()
End Sub
```

Running this code results in the output shown in Figure 2-7. As noted earlier, primitive values can be assigned directly within your code, but many developers seem unaware of the format for doing this with dates. Another key feature of the Date type is the capability to subtract dates in order to determine a difference between them. The Subtract method is demonstrated later in this chapter, with the resulting Timespan object used to output the number of milliseconds between the start and end time of a set of commands.

![](img/855329d412afe94041d9d66af91073f1_129_0.png)

## REFERENCE TYPES (CLASSES)

A lot of the power of Visual Basic is harnessed in objects. An object is defined by its class, which describes what data, methods, and other attributes an instance of that class supports. Thousands of classes are provided in the .NET Framework class library.

When code instantiates an object from a class, the object created is a reference type. Recall that the data contained in value and reference types is stored in different locations, but this is not the only difference between them. A class (which is the typical way to refer to a reference type) has additional capabilities, such as support for protected methods and properties, enhanced event-handling capabilities, constructors, and finalizers; and it can be extended with a custom base class via inheritance. Classes can also be used to define how operators such as "=" and "*" work on an instance of the class.

The intention of this section is to introduce you to some commonly used classes, and to complement your knowledge of the common value types already covered. This section examines the features of the Object, String, DBNull, and Array classes, as well as the Collection classes found in the System.Collections namespace.

### The Object Class

As noted earlier, the Object class is the base class for every type in .NET, both value and reference types. At its core, every variable is an object and can be treated as such.

Because the object class is the basis of all types, you can cast any variable to an object. Reference types maintain their current reference and implementation but are generically handled, whereas value types are taken from their current location on the stack and placed into the heap with a memory location associated with the object. This process is called 'boxing' because you are taking the value and shipping it from one location to another. Boxing is discussed in more detail in Chapter 8.

The key addition to your understanding of Object is that if you create an implementation of ToString in your class definition, then even when an instance of your object is cast to the type Object, your custom method will still be called. The following snippet shows how to create a generic object.

```vb
Dim objVar As Object
objVar = Me
CType(objVar, Form).Text = "New Dialog Title Text"
```

That object is then assigned a copy of the current instance of a Visual Basic form. In order to access the Text property of the original Form class, the Object must be cast from its declared type of Object to its
