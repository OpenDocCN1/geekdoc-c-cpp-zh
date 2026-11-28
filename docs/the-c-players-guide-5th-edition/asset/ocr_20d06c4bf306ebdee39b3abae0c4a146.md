```
What is your name, human? RB
```

The **Write** method is also helpful when assembling many small bits of text into a single line.

# The ReadKey Method

The **Console**.**ReadKey** method does not wait for the user to push enter before completing. It waits for only a single keypress. So if you want to do something like “Press any key to continue...,” you can use **Console. ReadKey**:

```
Console.WriteLine("Press any key when you're ready to begin.");
Console.ReadKey();
```

This code has a small problem. If a letter is typed, that letter will still show up on the screen. There is a way around this. There are two versions of the **ReadKey** method (called “overloads,” but we'll cover that in more detail in Level 13). One version, shown above, has no inputs. The other version has an input whose type is **bool**, which indicates whether the text should be “intercepted” or not. If it is intercepted, it will not be displayed in the console window. Using this version looks like the following:

```
Console.WriteLine("Press any key when you're ready to begin.");
Console.ReadKey(true);
```

# Changing Colors

The next few items we will talk about are not methods but properties. There are important differences between properties and variables, but for now, it is reasonable for us to just think of them as though they are variables.

The **Console** class provides variables that store the colors it uses for displaying text. We’re not stuck with just black and white! This is best illustrated with an example:

```
Console.BackgroundColor = ConsoleColor.Yellow;
Console.ForegroundColor = ConsoleColor.Black;
```

After assigning new values to these two variables, the console will begin using black text on a yellow background. **BackgroundColor** and **ForegroundColor** are both variables instead of methods, so we don’t use parentheses as we have done in the past. These variables belong to the **Console** class, so we access them through **Console.VariableName** instead of just by variable name like other variables we have used. These lines assign a new value to those variables, though we have never seen anything like **ConsoleColor.Yellow** or **ConsoleColor.Black** before. **ConsoleColor** is an enumeration, which we will learn more about in Level 16. The short version is that an enumeration defines a set of values in a collection and gives each a name. **Yellow** and **Black** are the names of two items in the **ConsoleColor** collection.

# The Clear Method

After changing the console’s background color, you may notice that it doesn’t change the window’s entire background, just the background of the new letters you write. You can use **Console’s Clear** method to wipe out all text on the screen and change the entire background to the newly set background color:

```
Console.Clear();
```