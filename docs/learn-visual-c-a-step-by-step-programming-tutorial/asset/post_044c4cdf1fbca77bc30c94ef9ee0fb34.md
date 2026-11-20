
```
if (balance - check < 0)
{
   trouble = true;
   SendLettertoAccount();
}
else
{
   trouble = false;
}
```

Here, the same two lines are executed if you are overdrawn (balance - check < 0), but if you are not overdrawn (else), the trouble flag is turned off.

Lastly, we can test multiple conditions by adding the else if statement: if (condition1)

```
if (condition1)
{
   [process this code]
}
else if (condition2)
{
   [process this code]
}
else if (condition3)
{
   [process this code]
}
else
{
   [process this code]
}
```

In this block, if condition1 is true, the code between the if and first else if line is executed. If condition1 is false, condition2 is checked. If condition2 is true, the indicated code is executed. If condition2 is not true, condition3 is checked. Each subsequent condition in the structure is checked until a true condition is found, an else statement is reached or the last closing brace is reached.

## Example

```
if (balance - check < 0)
{
   trouble = true;
   SendLettertoAccount();
}
else if (balance - check == 0)
{
    trouble = false;
    SendWarningLetter();
}
else
{
    trouble = false;
}
```

Now, one more condition is added. If your balance equals the check amount [else if (balance - check == 0)], you're still not in trouble, but a warning is mailed.

In using branching statements, make sure you consider all viable possibilities in the if/else if structure. Also, be aware that each if and else if in a block is tested sequentially. The first time an if test is met, the code block associated with that condition is executed and the if block is exited. If a later condition is also true, it will never be considered.

## Switch - Another Way to Branch

In addition to if/then/else type statements, the switch structure can be used when there are multiple selection possibilities. switch is used to make decisions based on the value of a single variable. The structure is: switch (variable)

```
{
    case [variable has this value]: [process this code]
        break;
    case [variable has this value]: [process this code]
        break;
    case [variable has this value]: [process this code]
        break;
    default:
        [process this code]
        break;
}
```

The way this works is that the value of variable is examined. Each case statement is then sequentially examined until the value matches one of the specified cases. Once found, the corresponding code is executed. If no case match is found, the code in the default segment (if there) is executed. The break statements transfer program execution to the line following the closing right brace. These statements are optional, but will almost always be there. If a break is not executed, all code following the case processed will also be processed (until a break is seen or the end of the structure is reached). This is different behavior than if statements where only one 'case' could be executed.

As an example, say we've written this code using the if statement: if (age == 5)

```
{
    category = "Kindergarten";
}
else if (age == 6)
{
    category = "First Grade";
}
else if (age == 7)
{
    category = "Second Grade";
}
else if (age == 8)
{
    category = "Third Grade";
}
else if (age == 9)
{
    category = "Fourth Grade";
}
else
{
    category = "Older Child";
}
```

This will work, but it is ugly code and difficult to maintain.

The corresponding code with switch is 'cleaner': switch (age)

```
{
    case 5:
        category = "Kindergarten";
        break;
    case 6:
        category = "First Grade";
        break;
    case 7:
        category = "Second Grade";
        break;
    case 8:
        category = "Third Grade";
        break;
    case 9:
        category = "Fourth Grade";
        break;
    default:
        category = "Older Child";
        break;
}
```

## Key Trapping

Recall in the savings example, there is nothing to prevent the user from typing in meaningless characters (for example, letters) into the text boxes expecting numerical data. We want to keep this from happening. Whenever getting input from a user using a text box control, we want to limit the available keys they can press. This process of intercepting and eliminating unacceptable keystrokes is called key trapping.

Key trapping is done in the KeyPress event method of a text box control. Such a method has the form (for a text box named txtText): private void txtText_KeyPress(object sender, KeyPressEventArgs e ) { }

What happens in this method is that every time a key is pressed in the corresponding text box, the KeyPressEventArgs class passes the key that has been pressed into the method via the char type e.KeyChar property. Recall the char type is used to represent a single character. We can thus examine this key. If it is an acceptable key, we set the e.Handled property to false. This tells Visual C# that this method has not been handled and the KeyPress should be allowed. If an unacceptable key is detected, we set e.Handled to true. This 'tricks' Visual C# into thinking the KeyPress event has already been handled and the pressed key is ignored.

We need some way of distinguishing what keys are pressed. The usual alphabetic, numeric and character keys are fairly simple to detect. To help detect non-readable keys, we can examine the key's corresponding Unicode value. Two values we will use are:

| Definition | Value |
| :--- | :--- |
| Backspace | 8 |
| Carriage return (<Enter> key) | 13 |

As an example, let's build a key trapping routine for our savings application example. We'll work with the txtDeposit control, knowing the KeyPress events for the other text box controls will be similar. There are several ways to build a key trapping routine. I suggest an if/else structure that, based on different values of e.KeyChar, takes different steps. If e.KeyChar represents a number, a decimal point or a backspace key (always include backspace or the user won't be able to edit the text box properly), we will allow the keypress (e.Handled = false). Otherwise, we will set e.Handled = true to ignore the keypress. The code to do this is: if (e.KeyChar >= '0' & e.KeyChar <= '9') {

```
// number values
e.Handled = false;
}
else if ((int) e.KeyChar == 8)
{
// backspace
e.Handled = false;
}
else if (e.KeyChar == '.')
{
// decimal point
e.Handled = false;
}
else
{
// any other character
e.Handled = true;
}
```

Note the use of single quotes to signify char types, the same type as e.KeyChar.

Note, this code does not eliminate one of the earlier identified problems. That is, there is nothing to keep the user from typing multiple decimal points. To solve this, we add some code to the ‘decimal point’ case: else if (e.KeyChar == '.')

```
{
// decimal point
if (txtText.Text.IndexOf(".") == -1)
{
    // no decimal yet
    e.Handled = false;
}
else
{
    // has decimal
    e.Handled = true;
}
}
```

In this new case, if there is no decimal point (determined using the IndexOf method), the keypress is allowed. If a decimal point is already there (IndexOf returns a positive value), the keypress is disallowed.

## Control Focus

Earlier we saw that, in a running application, only one control can have user interaction at any time. We say that control has **focus**. A text box with the cursor has focus – if the user begins typing, the typed characters go in that text box. If a button control has focus, that button can be ‘clicked’ by simply pressing the <Enter> key.

We also saw that the <Tab> key could be used to move from control to control, shifting the focus. Many times, you might like to move focus from one control to another in code, or programmatically. For example, in our savings example, once the user types in a Deposit Amount, it would be nice if focus would be moved to the Interest text box if the user presses <Enter>. We can do that with another ‘else’ structure in our KeyPress event.

To programmatically assign focus to a control, apply the **Focus** method to the control using this dot-notation: ControlName.Focus(); The ‘else if’ to do this in our txtDeposit text box key trapping routine would be: else if ((int) e.KeyChar == 13)

```
{
 // move focus
 txtInterest.Focus();
}
```

Here, if the <Enter> key is pressed (a Unicode value of 13), focus is shifted to the txtInterest text box control. We’ll now put this code with our earlier code to add complete key trapping capabilities to our savings application.
