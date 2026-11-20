
If you're using other classes in the java.util package, you can import the entire package by coding the import statement like this:

```
import java.util.*;
```

## Declaring and creating a Scanner object

Before you can use the Scanner class to read input from the console, you must declare a Scanner variable and create an instance of the Scanner class. I recommend that you create the Scanner variable as a class variable and create the Scanner object in the class variable initializer, as shown in line 6 of Listing 2-3:

```
static Scanner sc = new Scanner(System.in);
```

That way, you can use the sc variable in any method in the class.

To create a Scanner object, you use the new keyword followed by a call to the Scanner class constructor. Note that the Scanner class requires a parameter that indicates the input stream that the input comes from. You can use System.in here to specify standard keyboard console input.

## Getting input

To read an input value from the user, you can use one of the methods of the Scanner class that are listed in Table 2-6. As you can see, the primitive data type has a separate method.

| Table 2-6 | Scanner Class Methods That Get Input Values |
| :--- | :--- |
| Method | Explanation |
| boolean nextBoolean() | Reads a boolean value from the user. |
| byte nextByte() | Reads a byte value from the user. |
| double nextDouble() | Reads a double value from the user. |
| float nextFloat() | Reads a float value from the user. |
| int nextInt() | Reads an int value from the user. |
| String nextLine() | Reads a String value from the user. |
| long nextLong() | Reads a long value from the user. |
| short nextShort() | Reads a short value from the user. |

Notice in the first column of the table that each method listing begins with the type of the value that's returned by the method. The `nextInt` method, for example, returns an `int` value. Also, notice that each of the methods ends with an empty set of parentheses. That means that these methods don't require parameters. If a method does require parameters, the parameters are listed within these parentheses.

Because these methods read a value from the user and return a value, you most often use them in statements that assign the value to a variable. Line 11 in Listing 2-3, for example, reads an `int` and assigns it to a variable named `x`.

When the `nextInt` method is executed, the program waits for the user to enter a value in the console window. To let the user know what kind of input the program expects, usually you should call the `System.out.print` method before you call a Scanner method to get input. Line 10 in Listing 2-3 calls `System.out.print` to display the message `Enter an integer:` on the console. That way, the user knows that the program is waiting for input.

If the user enters a value that can't be converted to the correct type, the program crashes, which means that it terminates abruptly. As the program crashes, it displays a cryptic error message that indicates what caused the failure. If you enter `three` instead of an actual number, for example, the console window looks something like this:

![](img/a7a3ea72276c112c1453bb006c12f3e8_114_0.png)

```
Enter an integer: three Exception in thread "main" java.util.InputMismatchException
at java.util.Scanner.throwFor(Scanner.java:819)
at java.util.Scanner.next(Scanner.java:1431)
at java.util.Scanner.nextInt(Scanner.java:2040)
at java.util.Scanner.nextInt(Scanner.java:2000)
at JavaApp.App.main(ScannerApp.java:11)
```

This message indicates that an `exception` called `InputMismatchException` has occurred, which means that the program was expecting to see an integer but got something else instead. In Book II, Chapter 8, you find out how to provide for exceptions like these so that the program can display a friendlier message and give the user another shot at entering a correct value. Until then, you have to put up with the fact that if the user enters incorrect data, your program crashes ungracefully.

![](img/a7a3ea72276c112c1453bb006c12f3e8_114_1.png)

You can prevent the `nextInt` and similar methods from crashing with incorrect input data by first using one of the methods listed in Table 2-7 to test the next input to make sure it's valid. I haven't yet covered the Java statements you need to perform this test, but don't worry; in Book II, Chapter 8, I show you the solution.

Book II Chapter 2 Working with Variables and Data Types

| Method | Explanation |
| :--- | :--- |
| boolean hasNextBoolean() | Returns true if the next value entered by the user is a valid boolean value. |
| boolean hasNextByte() | Returns true if the next value entered by the user is a valid byte value. |
| boolean hasNextDouble() | Returns true if the next value entered by the user is a valid double value. |
| boolean hasNextFloat() | Returns true if the next value entered by the user is a valid float value. |
| boolean hasNextInt() | Returns true if the next value entered by the user is a valid int value. |
| boolean hasNextLong() | Returns true if the next value entered by the user is a valid long value. |
| boolean hasNextShort() | Returns true if the next value entered by the user is a valid short value. |

## Getting Input with the JOptionPane Class

If you're using a version of Java before Java 1.5, you don't have the luxury of using the Scanner class to read input directly from the user via a console window. You can use the JOptionPane class, however, to display simple dialog boxes such as the one shown in Figure 2-2 to get text input from the user. Then you can use the parse methods of the primitive-type wrapper classes to convert the text entered by the user to the appropriate primitive type.

Figure 2-2: A dialog box displayed by the JOptionPane class.

![](img/a7a3ea72276c112c1453bb006c12f3e8_115_0.png)

Although the JOptionPane class has many methods, the only one you need to use to get simple text input is the showInputDialog method. This method uses a single parameter that specifies the prompting message that's displayed in the dialog box. It returns a string value that you can then parse to the proper type.

The JOptionPane class is a part of the javax.swing package, so you need to add an import javax.swing.JOptionPane statement to the beginning of any program that uses this class.

Listing 2-4 shows a simple program that uses the JOptionPane class to get an integer value and display it on the console.

## Listing 2-4: A Program That Uses the JOptionPane Class to Get User Input

```
import javax.swing.JOptionPane;

public class DialogApp
{
   public static void main(String[] args)
   {
      String s;

      s = JOptionPane.showInputDialog
         ("Enter an integer: ");
      int x = Integer.parseInt(s);
      System.out.println("You entered " + x + ".");
   }
}
```

The following paragraphs describe the important lines in this program:

- 1 This line imports the JOptionPane class.
- 7–8 This statement displays an input dialog box with the prompt Enter an integer: and assigns the string entered by the user to the variable named s.
- 9 This statement uses the parseInt method of the Integer class to convert the string entered by the user to an integer.
- 10 This statement displays the integer value to confirm that the data entered by the user was converted properly to an integer.

This program terminates abruptly if the user enters anything other than an integer in the input dialog box. If the user enters ten, for example, the program terminates, and a cryptic message indicating that a NumberFormatException has occurred is displayed. In Book II, Chapter 8, you learn how to provide a more understandable message in this situation. Until then, just be careful to enter correct numbers when you use the JOptionPane class.

![](img/a7a3ea72276c112c1453bb006c12f3e8_116_0.png)

## Using enum to Create Your Own Data Types

You will often find yourself using a String or int variable that you want to constrain to just a few different values. For example, suppose you're writing a program that plays a card game and you want a way to represent the suit of each card. You could do that with a String variable whose value should be Hearts, Spades, Clubs, or Diamonds. Or you might use an int and use the value 1 to represent Hearts, 2 for Spades, 3 for Clubs, or 4 for Diamonds. But such a scheme is error prone. What if you assign a value of 5 to the int variable?

A better way is to create an enum, which is basically a custom variable type which has a limited set of possible values. To define an enum, you use the enum keyword (usually modified by public) followed by a list of possible values enclosed in brackets:

```
public enum CardSuit {HEARTS, SPADES, CLUBS, DIAMONDS}
```

You can declare variables using the enum's name as the data type:

```
CardSuit suit;
```

Then, you can assign a value by using the enum name followed by a period and any of the enum values, as in this example:

```
suit = CardSuit.HEARTS;
```

Here's a complete program that defines an enum, creates a variable of the enum's type, assigns a value, and prints the result:

```
public class EnumTest
{
    public enum CardSuit {HEARTS, SPADES, CLUBS, DIAMONDS}

    public static void main(String[] args)
    {
        CardSuit suit;
        suit = CardSuit.HEARTS;
        System.out.println("The suit is " + suit);
    }
}
```

This program displays the following line on the console:

The suit is HEARTS
