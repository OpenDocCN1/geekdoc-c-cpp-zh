![](bbox=[0.01, 0.11, 0.49, 0.4])

Figure 11-5 The Font window

Then, in the three statements that set the Font in the InitializeComponent() method in Figure 11-3, you can code the following:

```
this.label1.Font = myFont;
this.label2.Font = myFont;
this.label3.Font = myFont;
```

All three labels will display the same font: size 16 Courier New. If you want to change the font size or style later, you change it only in the one location where it is defined.

The Font class includes a number of overloaded constructors. For example, you can create a Font using two arguments (a type and a size) as follows:

```
System.Drawing.Font myFavoriteFont = new
System.Drawing.Font("Courier New", 12.5F);
```

The string you pass to the Font constructor is the name of the font. If you use a font name that does not exist in your system, the Font defaults to Microsoft Sans Serif. The second value is a float that represents the font size. Notice that you must use an F (or an f) following the Font size value constant when it contains a decimal point to ensure that the constant will be recognized as a float and not a double. The Font constructor parameter list contains a float for size; using a double will generate a compiler error indicating that the double cannot be converted to a float. (If you use an int as the font size, you do not need the f, because the int will automatically be cast to a float, but a numeric constant such as 12.5 is a double by default.) An alternative would be to instantiate a float constant or variable, as in the following example, and use its name in the argument to the Font constructor:

```
const float PREFERRED_SIZE = 12.5f;
```

> **NOTE**
> If you want to change the properties of several objects at once in the IDE, you can drag your mouse around them to create a temporary grouping, then change the property for all of them with one entry in the Properties list.

> **NOTE**
> In Chapter 2, you learned to use an f following a floating-point constant to indicate the float type.