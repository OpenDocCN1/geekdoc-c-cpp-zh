

## 常量

Variables by their very definition vary. Sometimes a program needs something that behaves in the same way as a variable but that doesn’t vary; this is unsurprisingly called a constant. Constants are declared in exactly the same way as variables except that the word final is added to the start of the line, and that the assignment of the value may only be performed once at most. So, to declare a final variable of type int:

```
final int MAXTURNS = 10;
```

It is important to note here that we can declare final objects, but that these may still be changed. This sounds paradoxical, but is quite simple to illustrate. If a class provides methods to alter its attributes (the so-called set methods, or mutators), then, even though an object is declared final, it can still be altered by calling one of these methods. However, declaring an object to be final does mean that it can only be initialised once, so an object variable can only refer to a single object for the duration of the program.

The same guidelines apply to choosing identifiers for constants. Many programmers also choose to give them an identifier that clearly shows that they are not allowed to change. The convention that is often used (and that is used in the programs in this book) is simply to write the name in CAPITALS. Capitalising built-in letter is also a possibility, but this can lead to clashes with existing built-in Java classes if done without careful thought.

Constants have two main uses. Sometimes they are used just for readability. Suppose a program made a lot of use of the mathematical constant PI. A programmer could write:

```
final double PI = 3.1415;
```

at the start of the program and then later use the constant in expressions such as:

```
area = PI * radius * radius;
circumference = 2 * PI * radius;
```

This makes the program much more readable. It also saves typing if the constant value is used in many places in the program and ensures that the value used is always precisely the same. It should be obvious that the statements above are far preferable to:

```
area=3.1415 * radius * radius;
circumference = 2 * 3.1415 * radius;
```

and that this a fine way to avoid errors or inaccuracies that might be caused by:

```
area=3.14 * radius * radius;
circumference = 2 * 3.1415 * radius;
```

Another use of constants is when a particular value is used in many places in a program and might need to be changed later. The value will never be changed while the program is running but it might change later for some other reason. Examples might be the number of games in a football season, the number of some item packed into a box, or the number of attempts allowed in a game. It’s far easier to declare that value as a constant; if it changes you only have to change it in one place.

## 输出

Up to now, we've learned how to write exciting programs, which might even do some useful things. However, I'm sure you'll agree that these things are neither exciting nor useful unless we can see what's going on. As it stands, you know how to create a variable, assign it a value, and manipulate this value. However, so far you've had to assume that the manipulated value is, in fact, whatever I say it is. Therefore, this would seem to be a good time to show you how to output messages to the screen.

In most books about programming or about a programming language the first program the reader sees is always the same. This first program always does nothing more than display the message hello, world or something very similar on the user's screen.

This is such a fine and longstanding tradition that it would be a shame to not to include this memorable program somewhere in this book, even if it isn't the first complete program. So here is my version of that very program in Java:

```
/* Hello.java - the traditional first program
   demonstrating output.

   Author : GPH
   Date   : 14th December 2002
   Platform : Linux (Red Hat 7.3) with JDK 1.4.1
*/

public class Hello
{
  public static void main (String args[])
  {
    System.out.println ("hello, world!")
  }
}
```

Again, this program defines a single method, and no attributes. You will recognise all the lines in it except one - line 13 - and you might even remember that from Chapter 6. This line actually uses a method already defined for you, in order to output a string to the screen. This method is called println and is defined as part of an object called System.out which we won't worry about too much, except to say that it almost always corresponds to the terminal from which the program was run. This method takes a single String parameter, which will be output to the screen, followed by a newline character.

Now, you may be wondering how on earth we can have single characters, integers or floating-point numbers output, if the method we're using will only accept a String as a parameter. Thankfully, the people who developed Java are clever, and thought of this. They designed Java so that char, int and double values can be added to the end of String variables automatically. This is also known as appending a value to a string.

So, for example:

```
int numWheels = 4;

System.out.println ("There's " +numWheels+ " wheels "
                    + "on my waggon.");
```

will produce the following output on the screen:

There's 4 wheels on my wagon.

If you need to do any sums in the middle of an output statement, you should put the sums inside parentheses just to make it clear what you're trying to do. In fact, this is usually only a problem if the sum is an addition. Consider the following variable assignments:

```
int numDucks = 4;
int numCoots = 2;
```

And the following two, subtly different, output statements:

```
System.out.println ("There are " + numDucks + numCoots
        + " birds here.");
System.out.println ("There are " + (numDucks + numCoots)
        + " birds here.");
```

Here we have a potential problem. In the first output statement, the values of numDucks and numCoots are appended to the output string one after the other, while in the second statement, the values are added together, and the result of this addition is appended to the output string. So the first statement outputs a nonsensical figure (42), while the second statement gives the correct figure (6).

Finally, you may sometimes want to output information to the screen, but without moving to a new line afterwards. Thankfully those clever Java people thought of that too, and provided another method with System.out, called print.

So, as a last example for this chapter:

```
System.out.print ("This is a line.");
System.out.print ("This is another line.");
```

will produce the output:

This is a line.This is another line.

## 对象反对！

The programs in this chapter are all very well and good. You will find that you can type them in using your Java system, and you will be able to run them. But there is something missing. Java is an object-oriented programming language; where have the objects gone?

It is true that the programs that you have seen in this chapter (so far!) have had no objects in them. In these examples Java has effectively been used without objects, as a procedural language. This is fine and allowed, and is sometimes what is needed. The real power of using Java comes when objects are used, however.

Let's look at the traditional first program once again, but this time with some added objects. An application is needed here – we need something in the “real world” to model as an object – so we’ll decide that Bruce has recently installed a new illuminated sign outside his hut. He plans to use it to display messages to all the other birds. Obviously, his first step is to find out whether his new sign will all work properly, and displaying “Hello, world!” on it would seem to be a good start.

The first step here is to model Bruce's sign as an object. More accurately, we need a model of a class that can represent all illuminated signs, and Bruce's sign will be an instance of the class. We need to identify the type's attributes and methods.

