We'll start by reading in a month number from the user and storing it in a String variable named input:

```
import static javax.swing.JOptionPane.*;

String input;
input = showInputDialog("Enter month number:");
```

Remember that when we use an input dialog, the input from the user returned to us by the showInputDialog() function is always a String value, even when the user enters a numerical value. Thus, in order to convert the user's input from a String value back into the corresponding numerical value, we must use the int() or float() function to do so. Here, we'll use the int() function for this purpose:

```
import static javax.swing.JOptionPane.*;

String input;
input = showInputDialog("Enter month number:");

int month;
month = int(input);
```

Next, we'll use an if-else-if-else statement to determine the number of days, given the month number, and then output that number of days in the console:

```
import static javax.swing.JOptionPane.*;

String input;
input = showInputDialog("Enter month number:");

int month;
month = int(input);

if (month == 2)
{
println("That month has 28 or 29 days");
}
else if ( (month == 4) || (month == 6) ||
(month == 9) || (month == 11) )
{
println("That month has 30 days.");
}
else
{
println("That month has 31 days.");
}
```