# 3.4.1 Displaying a Single Line of Text with Multiple Statements

Class Welcome2, shown in Fig. 3.10, uses two statements to produce the same output as that shown in Fig. 3.1. From this point forward, we highlight the new and key features in each code listing, as shown in lines 10–11 of Fig. 3.10.

```
// Fig. 3.10: Welcome2.cs
// Displaying one line of text with multiple statements.
using System;

class Welcome2
{
   // Main method begins execution of C# app
   static void Main()
   {
      Console.Write("Welcome to ");
      Console.WriteLine("C# Programming");
   } // end Main
} // end class Welcome2
```

![](bbox=[0.13, 0.41, 0.87, 0.46])

Fig. 3.10 | Displaying one line of text with multiple statements.

The app is almost identical to Fig. 3.1. We discuss the changes here. Line 2 states the purpose of this app. Line 5 begins the Welcome2 class declaration.

```
// Lines 10–11 of method Main
Console.Write("Welcome to ");
Console.WriteLine("C# Programming");
```

display one line of text in the console window. The first statement uses Console's method Write to display a string. Unlike writeline, after displaying its argument, Write does not position the screen cursor at the beginning of the next line in the console window—the next character the app displays will appear immediately after the last character that Write displays. Thus, line 11 positions the first character in its argument (the letter "C") immediately after the last character that line 10 displays (the space character before the string's closing double-quote character). Each Write or WriteLine statement resumes displaying characters from where the last Write or WriteLine statement displayed its last character.

# 3.4.2 Displaying Multiple Lines of Text with a Single Statement

A single statement can display multiple lines by using newline characters, which indicate to Console methods Write and WriteLine when they should position the screen cursor to the beginning of the next line. Like space characters and tab characters, newline characters are whitespace characters. The app of Fig. 3.11 outputs four lines of text, using newline characters to indicate when to begin each new line.