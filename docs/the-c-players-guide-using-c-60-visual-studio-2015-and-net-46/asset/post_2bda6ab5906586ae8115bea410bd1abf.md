
Once you've given the program above a shot, take a look at my code to accomplish this task below:

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace CylinderCalculator
{
    class Program
    {
        static void Main(string[] args)
        {
            // Print a greeting message. After all, why not?
            Console.WriteLine("Welcome to Cylinder Calculator 1.0!");

            // Read in the cylinder's radius from the user
            Console.Write("Enter the cylinder's radius: ");
            string radiusAsAString = Console.ReadLine();
            double radius = Convert.ToDouble(radiusAsAString);

            // Read in the cylinder's height from the user
            Console.Write("Enter the cylinder's height: ");
            string heightAsAString = Console.ReadLine();
            double height = Convert.ToDouble(heightAsAString);

            double pi = 3.141592654; // We'll learn a better way to do PI in the next chapter.

            // These are two standard formulas for volume and surface area
            // of a cylinder.
            // You can find them on Wikipedia:
            // http://en.wikipedia.org/wiki/Cylinder_(geometry)
            double volume = pi * radius * radius * height;
            double surfaceArea = 2 * pi * radius * (radius + height);

            // Now we output the results
            Console.WriteLine("The cylinder's volume is: " + volume +
                " cubic units.");
            Console.WriteLine("The cylinder's surface area is: " +
                surfaceArea + " square units.");

            // Wait for the user to respond before closing...
            Console.ReadKey();
        }
    }
}
```

Let's look at this a little at a time. The first part, with the using directives, is all template code that we discussed in Chapter 3.

The first thing we add is a simple welcome message to the user.

```
// Print a greeting message. After all, why not?
Console.WriteLine("Welcome to Cylinder Calculator 1.0!");
```

Again, this is basically identical to the Hello World program we did earlier. No surprises here.

## Chapter 8 User Input

Next, we prompt the user to enter the cylinder's radius and height and turn them into the right data type using the things we learned in this chapter:

```
// Read in the cylinder's radius from the user
Console.Write("Enter the cylinder's radius: ");
string radiusAsString = Console.ReadLine();
double radius = Convert.ToDouble(radiusAsString);

// Read in the cylinder's height from the user
Console.Write("Enter the cylinder's height: ");
string heightAsString = Console.ReadLine();
double height = Convert.ToDouble(heightAsString);
```

The first line is just simple output. We then read in the user's text and store it in a *string*. The third line uses more stuff we learned in this chapter and turns it into the correct data type. For this, I use the *double* type, but *float* or *decimal* would accomplish the same task with no meaningful difference. (You would just use `Convert.ToSingle` or `Convert.ToDecimal` instead.) We repeat the process with the cylinder's height.

We then define the value of Pi and use the math operations from the last chapter to calculate the volume and surface area of the cylinder.

```
double pi = 3.141592654; // We'll learn a better way to do PI in the next chapter...

// These are two standard formulas for volume and surface area of a cylinder.
// You can find them on Wikipedia: http://en.wikipedia.org/wiki/Cylinder_(geometry)
double volume = pi * radius * radius * height;
double surfaceArea = 2 * pi * radius * (radius + height);
```

Finally, we output the results to the user, again using stuff from our first Hello World program:

```
// Now we output the results
Console.WriteLine("The cylinder's volume is: " + volume + " cubic units.");
Console.WriteLine("The cylinder's surface area is: " + surfaceArea + " square units.");
```

And finally, we end the program by waiting for the user to press any key:

```
// Wait for the user to respond before closing...
Console.ReadKey();
```

And there we have it! Our first *useful C#* program!

### Escape Characters

When working with strings, we often run into things called escape characters. *Escape characters* (or *escape sequences*) are special sequence of characters that are supposed to have a different interpretation than what you actually see. These escape characters are designed to make it easy to represent characters that don't normally appear on the keyboard, or that the C# compiler will try to interpret as a part of the language, instead of just a normal character.

To handle this, we can take advantage of escape characters. In C#, you start an escape sequence with the backslash character (\). Inside of a string literal, you can use a backslash, followed by a quotation mark, to get it to recognize it as a quotation mark that belongs inside of the string, as opposed to one that indicates the end of the string:

```
Console.WriteLine("\"\"");
```

It is worth pointing out that even though `\"` is visually two characters, it is treated as only one. C# has lots of different escape characters that you'll find useful. For example, \t is the tab character, and \n is the newline character. You can see how this works in the following example:

```
Console.WriteLine("Text\non\nmore\nthan\none\nline.");
```

This will print out:

Text
on
more
than
one
line.

So what happens if you want to print out an actual backslash character? By default, the computer will try to take `\\` and combine it with the next letter to represent an escape character, since it marks the beginning of an escape sequence. To print out the backslash character, you will need to use two backslashes:

```
Console.WriteLine("C:\\Users\\RB\\Desktop\\MyFile.txt");
```

This will print out:

C:\Users\RB\Desktop\MyFile.txt

If you find that all of these extra slashes are kind of annoying, you can put the @ symbol before the text (called a *verbatim string literal*) which tells the computer to ignore escape characters in the string. The following line is equivalent to the previous one:

```
Console.WriteLine(@"C:\Users\RB\Desktop\MyFile.txt");
```

### String Interpolation

While we're on the subject of user input and output, there's a new feature of C# 6.0 that is worth talking about here. That is string formatting and the new string interpolation feature. It's pretty common when you're going to present something to the user to mix in some text with some code. Earlier in this chapter, we did this by concatenating the strings and code together with a "":

```
Console.WriteLine("The cylinder's volume is: " + volume + " cubic units.");
```

C# 6.0 introduces a new feature called string interpolation. This feature lets you write this same thing in a much more concise and readable way:

```
Console.WriteLine($"The cylinder's volume is: {volume} cubic units.");
```

String interpolation requires two steps. First, before the string, place a "$". This tells the C# compiler that this isn't just a normal string. It's one that has code embedded within it that needs to be evaluated. Within the string, when you want to put some code, you simply surround it with curly braces.

This translates to the same code as our first pass, but this is usually more readable, so it's usually preferred. The curly braces can contain any valid C# expression. It's not limited to just a single variable. That means you can do things like perform some simple math, or call a method, etc. You'll even get Visual Studio auto-completion and syntax highlighting inside the curly braces.

There's obviously a practical limit to how much you can stuff inside the curly braces before it becomes unreadable. At some point, the logic gets complicated and long enough that you lose track of how it's being formatted. At that point, it's better to pull the logic out onto a separate line and store it in a local variable.
