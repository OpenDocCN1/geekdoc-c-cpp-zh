
## LISTING 5.17 continued

```
quote = new JLabel (comedyQuote);
quote.setFont (new Font ("Helvetica", Font.BOLD, 24));
comedy = new JRadioButton ("Comedy", true);
comedy.setBackground (Color.green);
philosophy = new JRadioButton ("Philosophy");
philosophy.setBackground (Color.green);
carpentry = new JRadioButton ("Carpentry");
carpentry.setBackground (Color.green);
ButtonGroup group = new ButtonGroup ();
group.add (comedy);
group.add (philosophy);
group.add (carpentry);
QuoteListener listener = new QuoteListener ();
comedy.addActionListener (listener);
philosophy.addActionListener (listener);
carpentry.addActionListener (listener);
add (quote);
add (comedy);
add (philosophy);
add (carpentry);
setBackground (Color.green);
setPreferredSize (new Dimension(300, 100));
```

```
//**************************************************
// Represents the listener for all radio buttons.
//**************************************************
private class QuoteListener implements ActionListener
{
//--- Sets the text of the label depending on which radio
// button was pressed.
//------------------------------------------------------
public void actionPerformed (ActionEvent event)
{
Object source = event.getSource();
if (source == comedy)
    quote.setText (comedyQuote);
else
    if (source == philosophy)
        quote.setText (philosophyQuote);
    else
        quote.setText (carpentryQuote);
}
}
```

Note that unlike push buttons, both check boxes and radio buttons are toggle buttons, meaning that at any time they are either on or off. The difference is in how they are used. Independent options (choose any combination) are controlled with check boxes. Dependent options (choose one of a set) are controlled with radio buttons. If there is only one option to be managed, a check box can be used by itself. As we mentioned earlier, a radio button, on the other hand, makes sense only in conjunction with one or more other radio buttons.

Also note that check boxes and radio buttons produce different types of events. A check box produces an item event, and a radio button produces an action event. The use of different event types is related to the differences in button functionality. A check box produces an event when it is selected or deselected, and the listener could make the distinction if desired. A radio button, on the other hand, produces an event only when it is selected (the currently selected button from the group is deselected automatically).

## Summary of Key Concepts

- Conditionals and loops allow us to control the flow of execution through a method.
- An if statement allows a program to choose whether to execute a particular statement.
- A loop allows a program to execute a statement multiple times.
- Logical operators are often used to construct sophisticated conditions.
- Proper indentation is important for human readability; it shows the relationship between one statement and another.
- An if-else statement allows a program to do one thing if a condition is true and another thing if the condition is false.
- In a nested if statement, an else clause is matched to the closest unmatched if.
- The relative order of characters in Java is defined by the Unicode character set.
- The compareTo method can be used to determine the relative order of strings.
- A while statement executes the same statement until its condition becomes false.
- We must design our programs carefully to avoid infinite loops.
- An iterator is an object that helps you process a group of related items.
- The delimiters used to separate tokens in a Scanner object can be explicitly set as needed.
- An ArrayList object stores a list of objects and lets you access them using an integer index.
- When an ArrayList object is created, you specify the type of element that will be stored in the list.
- Radio buttons operate as a group, providing a set of mutually exclusive options.

## Exercises

Visit www.myprogramminglab.com to complete many of these Exercises online and get instant feedback.

- EX 5.1 What happens in the MinOfThree program if two or more of the values are equal? If exactly two of the values are equal, does it matter whether the equal values are lower or higher than the third?

- EX 5.2 What is wrong with the following code fragment? Rewrite it so that it produces correct output.

```
if (total == MAX)
if (total < sum)
System.out.println ("total == MAX and < sum.");
else
System.out.println ("total is not equal to MAX");
```

- EX 5.3 What is wrong with the following code fragment? Will this code compile if it is part of an otherwise valid program? Explain.

```
if (length = MIN_LENGTH)
System.out.println ("The length is minimal.");
```

- EX 5.4 What output is produced by the following code fragment?

```
int num = 87, max = 25;
if (num >= max*2)
System.out.println ("apple");
System.out.println ("orange");
System.out.println ("pear");
```

- EX 5.5 What output is produced by the following code fragment?

```
int limit = 100, num1 = 15, num2 = 40;
if (limit <= limit)
{
if (num1 == num2)
System.out.println ("lemon");
System.out.println ("lime");
}
System.out.println ("grape");
```

- EX 5.6 Put the following list of strings in lexicographic order as if determined by the compareTo method of the String class. Consult the Unicode chart in Appendix C.

- "Fred"
- "Ethel"
- "?-?-?-?"
- "({[]})"
- "Lucy"
- "ricky"
- "book"
- "*+*+*+*"
- "12345"
- "."
- "HEPHALUMP"
- "bookkeeper"
- "6789"
- ";+c?"
- "^^^^^^^^^^"
- "hephalump"

- EX 5.7 What output is produced by the following code fragment?

```java
int num = 0, max = 20;
while (num < max)
{
    System.out.println (num);
    num += 4;
}
```

- EX 5.8 What output is produced by the following code fragment?

```java
int num = 1, max = 20;
while (num < max)
{
    if (num%2 == 0)
        System.out.println (num);
    num++;
}
```

- EX 5.9 What is wrong with the following code fragment? What are three distinct ways it could be changed to remove the flaw?

```java
count = 50;
while (count >= 0)
{
    System.out.println (count);
    count = count + 1;
}
```

- EX 5.10 Write a while loop that verifies that the user enters a positive integer value.

- EX 5.11 Write a code fragment that reads and prints integer values entered by a user until a particular sentinel value (stored in SENTINEL) is entered. Do not print the sentinel value.

- EX 5.12 Write a method called maxOfTwo that accepts two integer parameters and returns the larger of the two.

- EX 5.13 Write a method called isLarger that accepts two floating point parameters (of type double) and returns true if the first parameter is greater than the second, and false otherwise.

- EX 5.14 Write a method called evenlyDivisible that accepts two integer parameters and returns true if the first parameter is evenly divisible by the second, or vice versa, and false otherwise. Return false if either parameter is zero.

- EX 5.15 Write a method called isAlpha that accepts a character parameter and returns true if that character is either an uppercase or lowercase alphabetic letter.

- EX 5.16 Write a method called floatEquals that accepts three floating point values as parameters. The method should return true if the first two parameters are equal within the tolerance of the third parameter.

- EX 5.17 Write a method called isIsosceles that accepts three integer parameters that represent the lengths of the sides of a triangle. The method returns true if the triangle is isosceles but not equilateral (meaning that exactly two of the sides have an equal length), and false otherwise.

- EX 5.18 Explain what would happen if the radio buttons used in the QuoteOptions program were not organized into a ButtonGroup object. Modify the program to test your answer.

## Programming Projects

Visit www.myprogramminglab.com to complete many of these Programming Projects online and get instant feedback.

- PP 5.1 Design and implement an application that reads an integer value from the user representing a year. The purpose of the program is to determine if the year is a leap year (and therefore has 29 days in February) in the Gregorian calendar. A year is a leap year if it is divisible by 4, unless it is also divisible by 100 but not 400. For example, the year 2003 is not a leap year, but 2004 is. The year 1900 is not a leap year because it is divisible by 100, but the year 2000 is a leap year because even though it is divisible by 100, it is also divisible by 400. Produce an error message for any input value less than 1582 (the year the Gregorian calendar was adopted).

- PP 5.2 Modify the solution to the previous project so that the user can evaluate multiple years. Allow the user to terminate the program using an appropriate sentinel value. Validate each input value to ensure it is greater than or equal to 1582.
