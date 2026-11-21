The Format method of the String class enables you to format data. It operates in a similar manner to the Console.WriteLine method, except that rather than displaying data to the console it returns the formatted result as a string. In this example, the positional parameters are replaced with the text representations of the values of the month field, the expression this.day + 1, and the expression this.year + 1900. The ToString method returns the formatted string as its result.

+   5. Display the Program.cs file in the Code and Text Editor window.

+   6. In the DoWork method, comment out the existing four statements. Add code to the DoWork method to declare a local variable named defaultDate, and initialize it to a Date value constructed by using the default Date constructor. Add another statement to DoWork to write the defaultDate variable to the console by calling Console.WriteLine.

![](bbox=[0.14, 0.33, 0.18, 0.37])

> Note The Console.WriteLine method automatically calls the ToString method of its argument to format the argument as a string.

The DoWork method should now look like this:

```
static void DoWork()
{
    ...
    Date defaultDate = new Date();
    Console.WriteLine(defaultDate);
}
```

+   7. On the Debug menu, click Start Without Debugging to build and run the program. Verify that the date January 1 1900 is written to the console.

+   8. Press the Enter key to return to the Visual Studio 2010 programming environment.

+   9. In the Code and Text Editor window, return to the DoWork method, and add two more statements. In the first statement, declare a local variable named weddingAnniversary and initialize it to July 4 2010. (In an example of supreme irony, I actually did get married on Independence Day and hence lost my independence!) In the second statement, write the value of weddingAnniversary to the console.

The DoWork method should now look like this:

```
static void DoWork()
{
    ...
    Date weddingAnniversary = new Date(2010, Month.July, 4);
    Console.WriteLine(weddingAnniversary);
}
```

![](bbox=[0.14, 0.88, 0.18, 0.92])

> Note When you type the new keyword, IntelliSense automatically detects that there are two constructors available for the Date type.