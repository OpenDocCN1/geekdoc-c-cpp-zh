
For better or worse, this does wipe out all the text currently on the screen (its primary objective, in truth), so you will want to ensure you do it only at the right moments.

## Changing the Window Title

Console also has a Title variable, which will change the text displayed in the console window’s title bar. Its type is a string.

```
Console.Title = "Hello, World!";
```

Just about anything is better than the default name, which is usually nonsense like “C:\Users\RB\Source\Repos\HelloWorld\HelloWorld\bin\Debug\net6.0\HelloWorld.exe”.

## The Beep Method

The Console class can even beep! (Before you get too excited, the only sound the console window can make is a retro 80’s square wave.) The Beep method makes the beep sound:

```
Console.Beep();
```

If you're musically inclined, there is a version that lets you choose both frequency and duration:

```
Console.Beep(440, 1000);
```

This Beep method needs two pieces of information to do its job. The first item is the frequency. The higher the number, the higher the pitch, but 440 is a nice middle pitch. (The Internet can tell you which frequencies belong to which notes.) The second piece of information is the duration, measured in milliseconds (1000 is a full second, 500 is half a second, etc.). You could imagine using Beep to play a simple melody, and indeed, some people have spent a lot of time doing just this and posting their code to the Internet.

## SHARPENING YOUR STRING SKILLS

Let's turn our attention to a few features of strings to make them more powerful.

### Escape Sequences

Here is a chilling challenge: how do you display a quote mark? This does not work:

```
Console.WriteLine("""); // ERROR: Bad quotation marks!
```

The compiler sees the first double quote as the start of a string and the second as the end. The third begins another string that never ends, and we get compiler errors.

An escape sequence is a sequence of characters that do not mean what they would usually indicate. In C#, you start escape sequences with the backslash character (\), located above the <Enter> key on most keyboards. A backslash followed by a double quote (\") instructs the compiler to interpret the character as a literal quote character within the string instead of interpreting it as the end of the string:

```
Console.WriteLine("\"\"");
```

The compiler sees the first quote mark as the string's beginning, the middle `\"` as a quote character within the text, and the third as the end of the string.
A quotation mark is not the only character you can escape. Here are a few other useful ones: `\t` is a tab character, `\n` is a new line character (move down to the following line), and `\r` is a carriage return (go back to the start of the line). In the console window, going down a line with `\n` also goes back to the beginning of the line.

So what if we want to have a literal `\` character in a string? There's an escape sequence for the escape character as well: `\\`. This allows you to include backslashes in your strings:

```
Console.WriteLine("C:\\Users\\RB\\Desktop\\MyFile.txt");
```

That code displays the following:
C:\Users\RB\Desktop\MyFile.txt

In some instances, you do not care to do an escape sequence, and the extra slashes to escape everything are just in your way. You can put the `@` symbol before the text (called a *verbatim string literal*) to instruct the compiler to treat everything exactly as it looks:

```
Console.WriteLine(@"C:\Users\RB\Desktop\MyFile.txt");
```

### String Interpolation

It is common to mix simple expressions among fixed text. For example:

```
Console.Write($"My favorite number is " + myFavoriteNumber + ".");
```

This code uses the `+` operator with strings to combine multiple strings (often called *string concatenation* instead of addition). We first saw this in Level 3, and it is a valuable tool. But with all of the different quotes and plusses, it can get hard to read. *String interpolation* allows you to embed expressions within a string by surrounding it with curly braces:

```
Console.WriteLine($"My favorite number is {myFavoriteNumber}.");
```

To use string interpolation, you put a `$` before the string begins. Within the string, enclose any expressions you want to evaluate inside of curly braces like `myFavoriteNumber` is above. It becomes a fill-in-the-blank game for your program to perform. Each expression is evaluated to produce its result. That result is then turned into a string and placed in the overall text.

String interpolation usually gives you much more readable code, but be wary of many long expressions embedded into your text. Sometimes, it is better to compute a result and store it in a variable first.

You can combine string interpolation and verbatim strings by using `$` and `@` in either order.

### Alignment

While string interpolation is powerful, it is only the beginning. Two other features make string interpolation even better: alignment and formatting.

Alignment lets you display a string with a specific preferred width. Blank space is added before the value to reach the desired width if needed. Alignment is useful if you structure text in a table and need things to line up horizontally. To specify a preferred width, place a comma and the desired width in the curly braces after your expression to evaluate:

```csharp
string name1 = Console.ReadLine();
string name2 = Console.ReadLine();
Console.WriteLine($"#1: {name1,20}");
Console.WriteLine($"#2: {name2,20}");
```

If my two names were Steve and Captain America, the output would be:

```
#1:                Steve
#2:     Captain America
```

This code reserves 20 characters for the name’s display. If the length is less than 20, it adds whitespace before it to achieve the desired width.

If you want the whitespace to be after the word, use a negative number:

```csharp
Console.WriteLine($"{name1,-20} - 1");
Console.WriteLine($"{name2,-20} - 2");
```

This has the following output:

```
Steve            - 1
Captain America  - 2
```

There are two notable limitations to preferred widths. First, there is no convenient way to center the text. Second, if the text you are writing is longer than the preferred width, it won’t truncate your text, but just keep writing the characters, which will mess up your columns. You could write code to do either, but there is no special syntax to do it automatically.

### Formatting

With interpolated strings, you can also perform formatting. Formatting allows you to provide hints or guidelines about how you want to display data. Formatting is a deep subject that we won’t exhaustively cover here, but let’s look at a few examples.

You may have seen that when you display a floating-point number, it writes out lots of digits. For example, `Console.WriteLine(Math.PI);` displays `3.141592653589793`. You often don’t care about all those digits and would rather round. The following instructs the string interpolation to write the number with three digits after the decimal place:

```csharp
Console.WriteLine($"Math.PI:{0.000}");
```

To format something, after the expression, put a colon and then a format string. This also comes after the preferred width if you use both. This displays `3.142`. It even rounds!

Any `0` in the format indicates that you want a number to appear there even if the number isn’t strictly necessary. For example, using a format string of `000.000` with the number `42` will display `042.000`.

In contrast, a `#` will leave a place for a digit but will not display a non-significant 0 (a leading or trailing 0):

```csharp
Console.WriteLine($"{42:#.##}"); // Displays "42"
Console.WriteLine($"{42.1234:#.##}"); // Displays "42.12"
```

You can also use the % symbol to make a number be represented as a percent instead of a fractional value. For example:

```csharp
float currentHealth = 4;
float maxHealth = 9;
Console.WriteLine($"[currentHealth/maxHealth:0.0%]"); // Displays "44.4%"
```

Several shortcut formats exist. For example, using just a simple P for the format is equivalent to 0.00%, and P1 is equal to 0.0%. Similarly, a format string of F is the same as 0.00, while F5 is the same as 0.00000.

You can use quite a few other symbols for format strings, but that is enough to give us a basic toolset to work with.

| Challenge | The Defense of Consolas | 200 XP |
|---|---|---|

The Uncoded One has begun an assault on the city of Consolas; the situation is dire. From a moving airship called the Manticoire, massive fireballs capable of destroying city blocks are being catapulted into the city.

![](img/9ce8c0e963fe8294e46e67b61b01d03b_87_0.png)

The city is arranged in blocks, numbered like a chessboard.

The city's only defense is a movable magical barrier, operated by a squad of four that can protect a single city block by putting themselves in each of the target's four adjacent blocks, as shown in the picture to the right.

For example, to protect the city block at (Row 6, Column 5) the crew deploys themselves to (Row 6, Column 4), (Row 5, Column 5), (Row 6, Column 6), and (Row 7, Column 5).

The good news is that if we can compute the deployment locations fast enough, the crew can be deployed around the target in time to prevent catastrophic damage to the city for as long as the siege lasts. The City of Consolas needs a program to tell the squad where to deploy, given the anticipated target. Something like this:

```
Target Row? 6
Target Column? 5
Deploy to:
(6, 4)
(5, 5)
(6, 6)
(7, 5)
(6, 5)
```

## Objectives:

- Ask the user for the target row and column.
- Compute the neighboring rows and columns of where to deploy the squad.
- Display the deployment instructions in a different color of your choosing.
- Change the window title to be "Defense of Consolas".
- Play a sound with Console.Beep when the results have been computed and displayed.
