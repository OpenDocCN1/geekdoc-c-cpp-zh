The subset array will contain the values for John and Diana (elements 0 and 1). The first number of the range must be less than or equal to the second number; otherwise, you will get a System.ArgumentOutOfRangeException exception. If the first number in the range and second number are the same, the result is a zero-length array.

You can also specify an expression of the form ^x as the starting element. In this case, y – 1 elements are retrieved counting back from element x (the elements are still retrieved in forward order, though). In the following statement, the subset array contains the values for Diana, James, and Francesca (starting backward from element 3, or 4 – 1 elements):

```
var subset = names[^3..^4];
```

# Iterating through an array

All arrays are actually instances of the System.Array class in the .NET libraries, and this class defines some useful properties and methods. For example, you can query the Length property to discover how many elements an array contains and iterate through all the elements of an array by using a for statement. The following sample code writes the array element values of the pins array to the console:

```
int[] pins = { 9, 3, 7, 2 };
for (int index = 0; index < pins.Length; index++)
{
    int pin = pins[index];
    Console.WriteLine(pin);
}
```

**Note** Length is a property and not a method, which is why you don’t use parentheses when you call it. You’ll learn about properties in Chapter 15, “Implementing properties to access fields.”

It’s common for new programmers to forget that arrays start at element 0 and that the last element is numbered Length – 1. Fortunately, C# provides the foreach statement, with which you can iterate through the elements of an array without worrying about these issues. For example, here’s the preceding for statement rewritten as an equivalent foreach statement:

```
int[] pins = { 9, 3, 7, 2 };
foreach (int pin in pins)
{
    Console.WriteLine(pin);
}
```

The foreach statement declares an iteration variable (in this example, int pin) that automatically acquires the value of each element in the array. The type of this variable must match the type of the elements in the array. The foreach statement is the preferred way to iterate through an array;