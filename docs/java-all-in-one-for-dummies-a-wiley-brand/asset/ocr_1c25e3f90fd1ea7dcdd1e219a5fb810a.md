| Wrapper | parse Method | Example |
|---|---|---|
| Float | parseByte(String) | float x = Float.parseFloat("19.95"); |
| Double | parseByte(String) | double x = Double.parseDouble("19.95"); |
| Character | (none) | |
| Boolean | parseBoolean | boolean x = Boolean.parseBoolean |
| (String) | ("true"); | |

You have no real reason to do this, of course, but as you see later in this chapter, you can use the parse methods to convert string values entered by the user to primitive types. That way, you can write programs that let the user enter numeric data via the console window.

Note that you don't need a parse method to convert a String to a Character. If you need to do that, you can find out how in Book IV, Chapter 1.

# Converting and Casting Numeric Data

From time to time, you need to convert numeric data of one type to another. You may need to convert a double value to an integer, or vice versa. Some conversions can be done automatically; others are done using a technique called casting. I describe automatic type conversions and casting in the following sections.

# Automatic conversions

Java can automatically convert some primitive types to others and do so whenever necessary. Figure 2-1 shows which conversions Java allows. Note that the conversions shown with dotted arrows in the figure may cause some of the value’s precision to be lost. An int can be converted to a float, for example, but large int values won’t be converted exactly because int values can have more digits than can be represented by the float type.